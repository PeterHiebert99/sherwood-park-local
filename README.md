# Sherwood Park Local (`sherwoodparklocal.ca`) — Zero-Budget Launch Runbook

This folder contains the complete, verified static production build of **Sherwood Park Local** (38 static SEO URLs, 1,348 cleaned Strathcona County businesses across 25 categories, 16 verified local events, 5 original local guides, public hygiene audit ledger, and Alberta PIPA `/privacy/`).

## 5-Minute Production Launch ($0/mo Fixed Cost)

1. **Domain (`~$18–$22 CAD/yr`):** Register `sherwoodparklocal.ca` (and optional `strathconalocal.ca` 301 redirect) via Cloudflare Registrar or Porkbun.
2. **Deploy Static Site (`$0/mo`):** Push `site/` to Vercel Free (`vercel --prod` or connect GitHub repo with output directory `site/`). `vercel.json` is pre-configured with clean URLs, security headers, and `/advertise` + `/claim` 301 redirects.
3. **Database (`$0/mo`):** Create a Supabase Free project and run `supabase/schema.sql` in the SQL Editor to enable live form intake (`submissions`) and dynamic Featured slot storage.
4. **Newsletter ESP (`$0/mo`):** Connect Kit Free (up to 10,000 subscribers) to `sherwoodparklocal.ca` DNS (SPF/DKIM/DMARC) and point `.js-sub-form` to your Kit form endpoint.
5. **Payments (`$0/mo` + 2.9% + 30¢/txn):** Create 2 Stripe Payment Links under a separate sole-proprietorship Stripe account (strictly separate from Built Different Roofing's GST-registered corp):
   - **Featured Monthly:** `$39 CAD/month`
   - **Founding Annual (First 10):** `$290 CAD/year` (regular `$390 CAD/year`)

## Rebuilding After Data Updates

```bash
python3 ../scripts/clean_directory.py
python3 ../scripts/build_site.py
python3 ../scripts/verify_site.py
```
