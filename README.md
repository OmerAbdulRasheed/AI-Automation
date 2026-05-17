# Email Automation with n8n — Auto Triage & Draft Replies

A self-hosted, model-agnostic email automation system that classifies incoming Gmail messages and creates draft replies automatically. Runs 24/7 on a single low-cost server with no human intervention required.

---

## What It Does

- **Classifies** every incoming email into: `inquiry`, `schedule`, or `spam`
- **Creates Gmail drafts** for inquiries and scheduling requests (human reviews and clicks Send)
- **Archives spam** automatically and labels it
- **Runs every 2 minutes**, 24/7
- **Model-agnostic** — swap between Claude, GPT-4o, Gemini with a one-line config change

---

## Architecture

```
Gmail (unread inbox)
    → n8n Schedule Trigger (every 2 min)
    → Gmail node: fetch unread batch
    → Deduplicate node (by message ID)
    → LiteLLM proxy → AI model (classification)
    → Route by category:
        ├── inquiry  → AI draft → Gmail: Create Draft → Mark as Read
        ├── schedule → AI draft → Gmail: Create Draft → Mark as Read
        └── spam     → Gmail: Label "SPAM" → Archive
    → Log to file
```

**Stack:**
- **n8n** — workflow engine (visual, no-code)
- **LiteLLM** — model-agnostic AI proxy (swap models via env var)
- **Docker Compose** — container orchestration
- **AWS EC2 t3.micro** — 1GB RAM, 20GB SSD

---

## Constraints & Requirements

| Constraint | Detail |
|-----------|--------|
| RAM | 1GB minimum (2GB recommended) |
| Disk | 20GB minimum |
| OS | Ubuntu 22.04 / 24.04 / 26.04 LTS |
| Docker | v24+ with Compose plugin |
| Gmail | OAuth2 — requires a domain name or ngrok for Google redirect URI |
| Domain | Required for Gmail OAuth (Google does not accept bare IPs) |
| AI API key | At least one: Anthropic, OpenAI, or Gemini |
| Ports | Only port 22 (SSH) open inbound — everything else internal |
| n8n access | Via SSH tunnel or temporary security group rule — never expose publicly without HTTPS |

---

## Cost Estimate

| Item | Monthly Cost |
|------|-------------|
| AWS t3.micro (1GB RAM, 20GB SSD) | ~$8.50 |
| Claude Haiku API (~100 emails/day) | ~$0.50 |
| Gmail API | Free |
| **Total** | **~$9/month** |

> To cut cost further: use Hetzner CX22 (4GB RAM) at ~$5.50/mo instead of AWS.

---

## Prerequisites

Before starting, you need:

- [ ] AWS account with an EC2 instance (t3.micro, Ubuntu 26.04, 20GB SSD)
- [ ] SSH access to the server (via key pair or Termius)
- [ ] At least one AI API key (Anthropic / OpenAI / Gemini)
- [ ] A Google Cloud account (free)
- [ ] ngrok account (free) — needed one time for Gmail OAuth setup

---

## Step 1 — AWS EC2 Setup

### Launch the instance
- **AMI**: Ubuntu 26.04 LTS (amd64)
- **Instance type**: t3.micro (1GB RAM)
- **Storage**: 20GB gp3
- **Security Group**:
  - Inbound: SSH port 22 — **My IP only** (not 0.0.0.0/0)
  - Inbound: HTTP port 5678 — **My IP only** (temporary, for n8n UI setup)
  - Outbound: All traffic allowed (default)

> Remove port 5678 inbound rule after setup is complete.

---

## Step 2 — Server Setup

SSH into your server, then run the following commands in order.

### Update system
```bash
sudo apt update && sudo apt upgrade -y
```

### Install Docker
```bash
sudo apt install -y ca-certificates curl gnupg lsb-release git
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable docker --now
sudo usermod -aG docker $USER
newgrp docker
```

Verify:
```bash
docker --version
docker compose version
```

### Create project directories
```bash
sudo mkdir -p /opt/email-bot/{litellm,n8n-data,logs,scripts}
sudo chown -R $USER:$USER /opt/email-bot
cd /opt/email-bot
```

> Note: Ubuntu 26.04 creates a 2GB swap file automatically. Verify with `free -h`.

---

## Step 3 — Configuration Files

### `.env`
Create `/opt/email-bot/.env`:
```env
N8N_HOST=YOUR_SERVER_IP
GEMINI_API_KEY=your-gemini-key
ANTHROPIC_API_KEY=your-anthropic-key
OPENAI_API_KEY=your-openai-key
LITELLM_MASTER_KEY=your-strong-random-secret
ACTIVE_MODEL=anthropic/claude-haiku-4-5
```

> Change `ACTIVE_MODEL` to swap the AI model. Restart LiteLLM after changing.

**Supported model values:**
| Model | ACTIVE_MODEL value |
|-------|-------------------|
| Claude Haiku (cheapest) | `anthropic/claude-haiku-4-5` |
| Claude Sonnet | `anthropic/claude-sonnet-4-6` |
| GPT-4o mini | `openai/gpt-4o-mini` |
| Gemini Flash | `gemini/gemini-2.0-flash` |

### `litellm/config.yaml`
Create `/opt/email-bot/litellm/config.yaml`:
```yaml
model_list:
  - model_name: active-model
    litellm_params:
      model: os.environ/ACTIVE_MODEL
      api_key: os.environ/ANTHROPIC_API_KEY

  - model_name: claude-sonnet
    litellm_params:
      model: anthropic/claude-sonnet-4-6
      api_key: os.environ/ANTHROPIC_API_KEY

  - model_name: gpt-4o-mini
    litellm_params:
      model: openai/gpt-4o-mini
      api_key: os.environ/OPENAI_API_KEY

  - model_name: gemini-flash
    litellm_params:
      model: gemini/gemini-2.0-flash
      api_key: os.environ/GEMINI_API_KEY

general_settings:
  max_tokens: 1024
  temperature: 0.3

litellm_settings:
  drop_params: true
  request_timeout: 30
```

> When switching providers (e.g. Anthropic → OpenAI), update the `api_key` field in the `active-model` entry to match the correct env var (e.g. `os.environ/OPENAI_API_KEY`).

### `docker-compose.yml`
Create `/opt/email-bot/docker-compose.yml`:
```yaml
services:
  n8n:
    image: n8nio/n8n:latest
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=${N8N_HOST}
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - WEBHOOK_URL=http://${N8N_HOST}:5678/
      - GENERIC_TIMEZONE=UTC
      - N8N_DIAGNOSTICS_ENABLED=false
      - N8N_SECURE_COOKIE=false
    volumes:
      - ./n8n-data:/home/node/.n8n
      - ./logs:/logs
    depends_on:
      - litellm

  litellm:
    image: ghcr.io/berriai/litellm:main-latest
    restart: unless-stopped
    ports:
      - "4000:4000"
    volumes:
      - ./litellm/config.yaml:/app/config.yaml
    command: ["--config", "/app/config.yaml", "--port", "4000", "--num_workers", "1"]
    environment:
      - GEMINI_API_KEY=${GEMINI_API_KEY}
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - LITELLM_MASTER_KEY=${LITELLM_MASTER_KEY}
      - ACTIVE_MODEL=${ACTIVE_MODEL}
```

---

## Step 4 — Start the Stack

```bash
cd /opt/email-bot
docker compose up -d
```

Verify both containers are running:
```bash
docker compose ps
```

Test LiteLLM is working:
```bash
curl -s -X POST http://localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer changeme123" \
  -H "Content-Type: application/json" \
  -d '{"model":"active-model","messages":[{"role":"user","content":"Say OK"}]}'
```

Expected: response containing `"content":"OK"`.

---

## Step 5 — Access n8n UI

n8n runs on port 5678. Access it via:

**Option A — SSH tunnel (secure, recommended for ongoing use)**
```bash
ssh -i your-key.pem -L 5678:localhost:5678 ubuntu@YOUR_SERVER_IP -N
```
Then open `http://localhost:5678` in your browser.

**Option B — Temporary security group rule**
Add inbound rule in AWS: Custom TCP, port 5678, My IP only.
Open `http://YOUR_SERVER_IP:5678` in browser.
Remove the rule after setup.

Complete the n8n account setup (email + password).

---

## Step 6 — Gmail OAuth Setup

### Why you need ngrok (or a domain)
Google OAuth2 does not accept bare IP addresses as redirect URIs. You must use a domain name or ngrok for the one-time OAuth setup. After the Gmail credential is saved in n8n, ngrok is no longer needed — n8n talks to Gmail directly over outbound HTTPS forever after.

### Install ngrok (one time only)
1. Sign up free at `ngrok.com` and get your authtoken
2. On the server:
```bash
curl -sSL https://ngrok-agent.s3.amazonaws.com/ngrok.asc | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null
echo "deb https://ngrok-agent.s3.amazonaws.com buster main" | sudo tee /etc/apt/sources.list.d/ngrok.list
sudo apt update && sudo apt install ngrok -y
ngrok config add-authtoken YOUR_NGROK_TOKEN
ngrok http 5678
```
3. Copy the `https://xxx.ngrok-free.app` URL shown in the output

### Update n8n to use ngrok URL
Before connecting Gmail, update `docker-compose.yml` to use the ngrok domain:
```yaml
- N8N_HOST=xxx.ngrok-free.app
- N8N_PROTOCOL=https
- WEBHOOK_URL=https://xxx.ngrok-free.app/
```
Then restart: `docker compose down && docker compose up -d`

### Google Cloud Console steps
1. Go to `console.cloud.google.com`
2. Create project → `N8N-Email-Automation`
3. **APIs & Services** → **Enable APIs** → enable **Gmail API**
4. **APIs & Services** → **OAuth consent screen**:
   - User type: External
   - App name: `email-bot`
   - Support email: your Gmail
   - Save and Continue through all steps
5. **Test users** → Add your Gmail address (required while app is in Testing mode)
6. **APIs & Services** → **Credentials** → **Create Credentials** → **OAuth 2.0 Client ID**:
   - Application type: Web application
   - Authorized redirect URI: `https://xxx.ngrok-free.app/rest/oauth2-credential/callback`
   - Click Create
7. Copy **Client ID** and **Client Secret**

### Add Gmail credential in n8n
1. n8n → Credentials → Add credential → **Gmail OAuth2 API**
2. Paste Client ID and Client Secret
3. Click **Connect** → authorize with your Gmail account
4. Save

> Once saved, stop ngrok. The credential works permanently without it.

---

## Step 7 — Add LiteLLM Credential in n8n

1. n8n → Credentials → Add credential → **Header Auth**
2. Name: `LiteLLM Auth`
3. Header Name: `Authorization`
4. Header Value: `Bearer your-strong-random-secret`
5. Save

---

## Step 8 — Import the Workflow

1. In n8n → top left `+` → **Import from file**
2. Select `email-bot-workflow.json`
3. The workflow loads with all nodes pre-configured
4. Fix the following nodes manually (credential dropdowns reset on import):
   - **Fetch Unread Emails** → select your Gmail credential
   - **Classify Email** → select LiteLLM Auth; set Specify Body to **Using JSON**; paste body from `classify-body.json`
   - **Generate Draft Reply** → select LiteLLM Auth; set Specify Body to **Using JSON**; paste body from `draft-body.json`
   - **Label as Spam** → select your Gmail credential
   - **Archive Spam** → select your Gmail credential; set Message ID to `={{ $json.id }}`
   - **Create Gmail Draft** → select your Gmail credential
   - **Mark as Read** → select your Gmail credential
5. In **Deduplicate** node → set Compare to **Selected Fields** → add field `id`
6. Click **Save**
7. Toggle the workflow to **Active**

### classify-body.json (paste into Classify Email node)
```json
{"model":"active-model","temperature":0.1,"max_tokens":100,"messages":[{"role":"system","content":"You are an email classifier. You MUST respond with ONLY a JSON object, no other text, no markdown, no code blocks. Example: {\"category\":\"inquiry\",\"confidence\":0.95,\"reason\":\"customer asking about pricing\"}. Categories: inquiry=customer questions about products/services/pricing, schedule=booking meetings/calls, spam=cold sales/marketing/newsletters."},{"role":"user","content":"={{ 'Subject: ' + $json.subject + ' From: ' + $json.from + ' Body: ' + $json.snippet }}"}]}
```

### draft-body.json (paste into Generate Draft Reply node)
```json
{"model":"active-model","temperature":0.4,"max_tokens":300,"messages":[{"role":"system","content":"You are a professional email assistant. Write a helpful 3-5 sentence reply draft. For inquiries: acknowledge warmly, say the team will follow up with specifics. For scheduling: express interest, ask for preferred times. Do NOT invent pricing or make commitments. End with: Best regards, Omer | Nifty"},{"role":"user","content":"={{ 'Category: ' + $('Parse Classification').item.json.category + ' From: ' + $('Parse Classification').item.json.from + ' Subject: ' + $('Parse Classification').item.json.subject + ' Body: ' + $('Parse Classification').item.json.body }}"}]}
```

---

## Step 9 — Parse Classification Code Node

The Parse Classification node must use this code (handles AI responses that wrap JSON in markdown code blocks):

```javascript
const raw = $json.choices[0].message.content.trim();
let parsed;

const cleaned = raw.replace(/```json\n?/g, '').replace(/```\n?/g, '').trim();

try {
  parsed = JSON.parse(cleaned);
} catch(e) {
  const match = cleaned.match(/\{[^}]+\}/);
  if (match) {
    try {
      parsed = JSON.parse(match[0]);
    } catch(e2) {
      parsed = { category: 'inquiry', confidence: 0.5, reason: 'parse error' };
    }
  } else {
    parsed = { category: 'inquiry', confidence: 0.5, reason: 'parse error' };
  }
}

const prev = $('Fetch Unread Emails').item.json;

return {
  messageId: prev.id,
  threadId: prev.threadId,
  from: prev.from,
  subject: prev.subject || '(no subject)',
  snippet: prev.snippet || '',
  body: prev.text || prev.snippet || '',
  category: parsed.category,
  confidence: parsed.confidence,
  reason: parsed.reason
};
```

---

## Step 10 — Log to File Code Node

The `fs` module is blocked in n8n. Use this code instead (logs to n8n execution history):

```javascript
const classification = $('Parse Classification').item.json;
const action = classification.category === 'spam' ? 'archived' : 'draft_created';

const logEntry = {
  ts: new Date().toISOString(),
  message_id: classification.messageId,
  from: classification.from,
  subject: classification.subject,
  category: classification.category,
  confidence: classification.confidence,
  reason: classification.reason,
  action: action
};

console.log(JSON.stringify(logEntry));

return { logged: true, action, ...logEntry };
```

---

## Step 11 — Health Check Script

Create `/opt/email-bot/scripts/health-check.sh`:
```bash
#!/bin/bash
N8N=$(curl -sf http://localhost:5678/healthz)
LLM=$(curl -sf http://localhost:4000/health)
if [ -z "$N8N" ] || [ -z "$LLM" ]; then
  cd /opt/email-bot && docker compose restart >> /opt/email-bot/logs/health.log 2>&1
fi
```

```bash
chmod +x /opt/email-bot/scripts/health-check.sh
```

Add to crontab (`crontab -e`):
```
*/5 * * * * /opt/email-bot/scripts/health-check.sh
```

---

## Swapping AI Models

To switch the AI model at any time:

1. Edit `.env`:
   ```bash
   nano /opt/email-bot/.env
   ```
   Change `ACTIVE_MODEL=` to any supported value (see table in Step 3)

2. If switching providers (e.g. Anthropic → OpenAI), also update `litellm/config.yaml` — change the `api_key` in the `active-model` entry to match the new provider's env var

3. Restart LiteLLM:
   ```bash
   cd /opt/email-bot && docker compose down && docker compose up -d
   ```

> Use `docker compose down && docker compose up -d` (not just `restart`) to reload `.env` changes.

---

## Testing

Send these 3 test emails to your monitored inbox:

| Test | Subject | Body | Expected result |
|------|---------|------|----------------|
| Inquiry | "Pricing question" | "Hi, I'm interested in your product. Can you tell me your pricing plans? We have a team of 10." | Gmail draft created |
| Scheduling | "Can we book a call this week?" | "I'd love to schedule a 30-minute demo call. Are you free Thursday or Friday?" | Gmail draft created |
| Spam | "We can grow your SEO rankings..." | "Hi, we offer guaranteed SEO results..." | Labelled SPAM + archived |

Check the Drafts folder in Gmail after 2 minutes.

---

## Backup

Run weekly to back up all workflows and credentials:
```bash
docker run --rm \
  -v /opt/email-bot/n8n-data:/data \
  -v /opt/email-bot:/backup \
  alpine tar czf /backup/n8n-backup-$(date +%Y%m%d).tar.gz /data
```

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| LiteLLM returns 401 | Check `LITELLM_MASTER_KEY` matches in `.env` and n8n Header Auth credential |
| LiteLLM returns 404 model not found | Model name wrong in `ACTIVE_MODEL` — check supported values above |
| LiteLLM returns 404 `active-model` not found | `api_key` in `litellm/config.yaml` active-model entry points to wrong provider env var |
| LiteLLM returns 429 rate limit | Upgrade API plan or switch to a different model |
| LiteLLM `.env` changes not picked up | Use `docker compose down && docker compose up -d` not `restart` |
| n8n shows "secure cookie" error | Add `N8N_SECURE_COOKIE=false` to docker-compose environment |
| Gmail OAuth redirect error | Google requires a domain — use ngrok (see Step 6) |
| Gmail OAuth "access blocked" error | Add your Gmail as a Test User in Google Cloud OAuth consent screen |
| n8n JSON body "bad control character" | Paste JSON as a single line with no line breaks — use the provided .json files |
| Emails wrongly classified as spam | Check Parse Classification node code — parse errors should default to `inquiry` not `spam` |
| Archive Spam "Invalid id value" | Set Message ID to `={{ $json.id }}` (not `$json.messageId`) in Archive Spam node |
| Deduplicate "'labels.3.id' field missing" | Set Compare to "Selected Fields" → field: `id` |
| Module 'fs' is disallowed | Replace fs.appendFileSync logging with console.log (see Step 10) |
| Container won't start | Check logs: `docker logs email-bot-n8n-1 --tail 50` |
| Emails processed twice | Set Deduplicate node Compare to "Selected Fields" → `id` |

---

## File Structure

```
/opt/email-bot/
├── docker-compose.yml        ← container definitions
├── .env                      ← secrets (never commit this)
├── litellm/
│   └── config.yaml           ← model routing config
├── n8n-data/
│   └── database.sqlite       ← workflows, credentials, execution history
├── logs/
│   └── health.log            ← health check restarts
└── scripts/
    └── health-check.sh       ← auto-restart on failure
```

---

## Security Notes

- Never expose port 5678 publicly without HTTPS and a domain
- Never commit `.env` to git — add it to `.gitignore`
- Use a strong random `LITELLM_MASTER_KEY` — not `changeme123`
- Restrict SSH inbound to your IP only in AWS Security Groups
- Gmail OAuth token is stored encrypted in n8n's SQLite database
- ngrok is only needed during initial OAuth setup — stop it afterwards
