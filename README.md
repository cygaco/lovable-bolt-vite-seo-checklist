# Lovable, Bolt, and Vite Pre-Launch SEO & Launch Checklist

A practical, copy-paste pre-launch checklist for solo founders shipping apps built with **Lovable, Bolt, Vite, v0, Replit, or Cursor**. Grounded in passive scans of **105 real founder launches** (December 2026).

- **Free Lovable SEO & AI Search Check (30s, zero signup):** [https://www.vladz.ai/check/lovable-seo-geo](https://www.vladz.ai/check/lovable-seo-geo)
- **Free Bolt Launch Readiness Check:** [https://www.vladz.ai/check/bolt-launch-readiness](https://www.vladz.ai/check/bolt-launch-readiness)
- **Full 5-Area Launch Check:** [https://www.vladz.ai/check](https://www.vladz.ai/check)

## 1. Search & AI Visibility (Google, ChatGPT, Claude, Perplexity)

- [ ] **No blank JS shell (`AI-01`):** Confirm your homepage, pricing, and public docs return real text in raw server HTML (23.5% of Lovable/Bolt/Vite SPAs failed this in our N = 105 study). Test free at [https://www.vladz.ai/tools/ssr-hydration-checker](https://www.vladz.ai/tools/ssr-hydration-checker).
- [ ] **Allow live AI search bots:** Verify `robots.txt` does not block `Googlebot`, `Bingbot`, `OAI-SearchBot`, `Claude-SearchBot`, or `PerplexityBot`. Test free at [https://www.vladz.ai/tools/robots-txt-ai-tester](https://www.vladz.ai/tools/robots-txt-ai-tester).
- [ ] **3-Index Coverage:** Submit your sitemap to Google Search Console AND Bing Webmaster Tools (with IndexNow pings for ChatGPT Search), and check `site:yourdomain.com` on Brave Search (Claude's index). Full guide: [https://www.vladz.ai/guides/3-index-ai-search-playbook-gsc-regex-indexnow-brave](https://www.vladz.ai/guides/3-index-ai-search-playbook-gsc-regex-indexnow-brave).
- [ ] **Structured Data & Titles:** Keep `<title>` under 60 characters, `meta description` 135 to 158 characters, self-canonical tags, and valid `application/ld+json` markup.

## 2. Privacy & Trust Links (Technical Check, Not Legal Advice)

- [ ] **Visible `/privacy` and `/terms` links in your footer:** 35.3% of Lovable/Bolt/Vite SPAs missed a Privacy Policy link and 41.2% missed Terms of Service in Wave 3.
- [ ] **No trackers before consent:** Verify analytics or ad pixels respect visitor consent and every loaded third-party script is named in your Privacy Policy. Test free at [https://www.vladz.ai/tools/privacy-policy-scanner](https://www.vladz.ai/tools/privacy-policy-scanner).

## 3. Security & Database Rules

- [ ] **Zero private keys in browser bundles:** Confirm zero `sk_live_`, Supabase `service_role`, or private AI API keys sit inside `VITE_*` or `NEXT_PUBLIC_*` variables.
- [ ] **Browser security headers:** Configure `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, and `X-Frame-Options` (missed by 69.5% of Wave 3 launches).
- [ ] **Supabase Row Level Security (RLS):** Confirm every user-data table has RLS enabled and tested with two separate accounts. Guide: [https://www.vladz.ai/guides/check-supabase-rls-before-launch](https://www.vladz.ai/guides/check-supabase-rls-before-launch).

## 4. Marketing & 390px Phone Experience

- [ ] **390px phone taps and hero clarity:** Enlarge buttons smaller than `44x44px` (89.8% failure rate across Wave 3) and trim competing hero actions (86.4% failure rate).
- [ ] **Open Graph cards under 300 KB:** Ship a `1200x630` share image under 300 KB so WhatsApp, X, Slack, and iMessage render cleanly.
- [ ] **Survive `?utm_*` and `?fbclid` redirects:** Test free at [https://www.vladz.ai/tools/utm-redirect-tester](https://www.vladz.ai/tools/utm-redirect-tester).

## Copyable Read-Only Prompt for Your Coding Agent

```text
Run a strictly READ-ONLY pre-launch audit of this repository (do NOT edit files or print secret values):
1. Check whether our public homepage and pricing page render real text in raw server HTML or an empty client root div.
2. Check public/robots.txt for rules blocking Googlebot, Bingbot, OAI-SearchBot, Claude-SearchBot, or PerplexityBot.
3. Scan client code and VITE_* / NEXT_PUBLIC_* env vars for exposed private keys.
4. Check for /privacy and /terms footer links and browser security headers (CSP, HSTS, nosniff, X-Frame-Options).
5. Flag mobile tap targets smaller than 44x44px or body copy below 12px on 390px screens.
Return a prioritized table with exact file paths before proposing any edits.
```

MIT License · Maintained by Vladislav Zhirnov ([https://www.vladz.ai](https://www.vladz.ai))
