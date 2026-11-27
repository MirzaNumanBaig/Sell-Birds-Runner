# Run Sellbird on your own computer

1. Python 3.11+ (macOS: `brew install python@3.13`).
2. `git clone https://github.com/MirzaNumanBaig/Sell-Birds-Runner.git && cd Sell-Birds-Runner && git checkout oracle-deploy`
3. `python3.13 -m venv .venv && source .venv/bin/activate && pip install -e . && python -m playwright install chromium`
4. `claude login` (your Claude plan).
5. `cp .env.example .env` and type your keys yourself: TINYFISH_API_KEY, REOON_API_KEY, GMAIL_CLIENT_ID, GMAIL_CLIENT_SECRET. Never commit or paste them.
6. `cp deploy/sellbird.local.yaml sellbird.local.yaml && cp deploy/product_knowledge.md skills/product_knowledge.md`
7. Fill the three TODOs in sellbird.local.yaml: persona.email, product.offer.booking_url, compliance.postal_address.
8. `sellbird signals --confirm FOUND_IN_SERP,CONTACT_FOUND,DECISION_MAKER_TITLE,LIKELY_OWNER,REGISTRY_VERIFIED,NO_ONLINE_BOOKING,TECH_STACK,SITE_PAGE_COUNT,NO_SCHEMA_MARKUP,RUNNING_GOOGLE_ADS`
9. `sellbird discover --providers`, then `sellbird discover --provider tinyfish --estimate`, then without `--estimate`, then `sellbird profile` and `sellbird status`.
10. `sellbird dashboard` and open the printed link yourself. Never paste that link anywhere.

Rules: require_approval stays true, autopilot stays off, nothing is approved or sent without you. Do not run `sellbird run` until a sending mailbox, warmup, postal address and booking link are in place.
