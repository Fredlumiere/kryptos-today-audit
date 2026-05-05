# kryptos-today-audit

Weekly Lighthouse + SEO + GEO audit of [https://kryptos.today](https://kryptos.today). Runs every Monday 10:00 UTC; results published to a Basic-Auth-gated Vercel dashboard.

## Setup

```bash
npm install --package-lock-only
git add -A
git commit -m "migrate to Vercel + Basic Auth"
gh repo create Fredlumiere/kryptos-today-audit --public --source=. --remote=origin --push

# Link to Vercel (creates the project on first deploy from CLI)
vercel link --project=kryptos-audit --yes

# Set Basic Auth env vars in Vercel project (Production env)
vercel env add AUDIT_USER production       # value: kryptos
vercel env add AUDIT_PASSWORD production   # value: <strong random>

# Set GH secret for the weekly cron deploy step
gh secret set VERCEL_TOKEN --repo Fredlumiere/kryptos-today-audit -b "<vercel personal access token>"

# Trigger the first run
gh workflow run audit.yml --repo Fredlumiere/kryptos-today-audit
```

## Manual one-shot

```bash
bash run.sh
```

Reads `urls.txt`, runs `unlighthouse-ci`, deploys to Vercel production.
Requires `vercel whoami` to return your account.

## Dashboard access

`https://kryptos-audit.vercel.app` (Vercel auto-assigns; set a custom domain in the Vercel project for a stable link). Behind Basic Auth — credentials live in your password manager, NEVER in this repo.

## What gets audited

The scheduled run feeds Unlighthouse the live `https://kryptos.today/sitemap.xml` so the URL set tracks the site automatically — adding a phase or a theory automatically adds it to the next audit. The manual `urls.txt` is a curated 15-URL set for quick spot-checks.

## Generating the PDF fix list

After the first audit completes:

```bash
mkdir -p pdf-build
# Replace <user>:<pwd> with the Basic Auth creds
curl -s -u <user>:<pwd> https://kryptos-audit.vercel.app/assets/payload.js -o pdf-build/payload.js
curl -s -u <user>:<pwd> https://kryptos-audit.vercel.app/ci-result.json -o pdf-build/ci-result.json
python3 ~/playbooks/seo-foundation/scripts/extract.py
# Then build the HTML report from the playbook template, render to PDF with headless Chrome.
```

See `~/playbooks/seo-foundation/SETUP.md` Phase 3 for the full PDF build flow.
