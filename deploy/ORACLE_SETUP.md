# Sellbird on an Oracle Cloud Always Free VM

Goal: Sellbird runs 24/7 on a small Linux server. Nothing sends without your approval in the Outbox. Autopilot stays off.

## Part A. Things only you can do
1. Create an Oracle Cloud account and an Ubuntu 22.04/24.04 VM (Always Free, ARM Ampere A1 or AMD micro). Add your SSH public key. Keep all ports closed except SSH (22).
2. A dedicated sending domain (not your main one) and a Google Workspace mailbox on it. Add SPF, DKIM, DMARC at your domain provider.
3. Warmup service for that mailbox (TrulyInbox is Sellbird's recommended one). Wait 2-4 weeks before cold email. Not needed to find leads and write drafts.
4. An email-verifier key (Reoon free tier is 600 checks a month). Without one, addresses are marked "guess" and never sent.
5. A postal address you receive mail at (street address, PO box or virtual mailbox). CAN-SPAM requires it in every cold email.
6. Your TinyFish API key from https://agent.tinyfish.ai/api-keys.
7. A booking link (Cal.com or Calendly).
8. Run `claude login` on the server yourself (browser sign-in with your Claude plan). Type keys into `.env` yourself. Never paste keys into a chat.

## Part B. Server setup (run on the VM)
```bash
sudo apt-get update && sudo apt-get install -y git python3 python3-venv python3-pip curl
# Claude Code CLI (Sellbird's writer and reply handler call `claude -p`)
curl -fsSL https://claude.ai/install.sh | bash
claude login

git clone https://github.com/ethanplusai/sellbird.git ~/sellbird
cd ~/sellbird
python3 -m venv .venv && source .venv/bin/activate
pip install -e . && python -m playwright install --with-deps chromium
cp .env.example .env && nano .env      # add TINYFISH_API_KEY, verifier key, Gmail OAuth
```
If `python3 --version` is below 3.11, install python3.13 first.

## Part C. Load the prepared config
Copy `deploy/sellbird.local.yaml` to `~/sellbird/sellbird.local.yaml` and `deploy/product_knowledge.md` to `~/sellbird/skills/product_knowledge.md`. Then edit three TODOs in `sellbird.local.yaml`: `persona.email`, `product.offer.booking_url`, `compliance.postal_address`.

Confirm the free signals (they live in the database, so redo this on the server):
```bash
sellbird signals --confirm FOUND_IN_SERP,CONTACT_FOUND,DECISION_MAKER_TITLE,LIKELY_OWNER,REGISTRY_VERIFIED,NO_ONLINE_BOOKING,TECH_STACK,SITE_PAGE_COUNT,NO_SCHEMA_MARKUP,RUNNING_GOOGLE_ADS
sellbird discover --providers          # TinyFish should say ready
sellbird discover --estimate
sellbird discover --provider tinyfish
sellbird profile
sellbird status
```
Gmail: put the OAuth client id and secret in `.env`, then `sellbird gmail auth`, then `sellbird gmail test`.

## Part D. Keep it running and reach the dashboard
Create `/etc/systemd/system/sellbird.service`:
```
[Unit]
Description=Sellbird
After=network-online.target
[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/sellbird
ExecStart=/home/ubuntu/sellbird/.venv/bin/sellbird run
Restart=on-failure
[Install]
WantedBy=multi-user.target
```
```bash
sudo systemctl daemon-reload && sudo systemctl enable --now sellbird
```
Do not start `sellbird run` until `require_approval: true` is confirmed in the config and you are ready. Dashboard: `ssh -L 5555:127.0.0.1:5555 ubuntu@SERVER_IP`, then `sellbird dashboard --url` on the server and open the link locally. Never expose port 5555 publicly.

Back up `data/`, `.env`, `sellbird.local.yaml` and `skills/` regularly.

## Part E. Prompt to give Claude Code on the server
"Read CLAUDE.md and deploy/ORACLE_SETUP.md in this repo. Finish the install, load my config, confirm the signals, run discovery with TinyFish, and report each command's result. Never turn on autopilot, never approve or send anything, never print my keys. List what is still blocked on me."

When done, tell me: the output of `sellbird status`, `sellbird discover --providers`, and what's still blocked. I'll update the control panel and continue.
