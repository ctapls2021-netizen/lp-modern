# Modern Roofing — Landing Pages (`lp.modernroofing.net`)

Static Astro replica of the complete `lp.modernroofing.net` WordPress installation so WordPress on GoDaddy can be retired safely without losing any landing page, asset, form, or tracking tag.

## Pages Included
- `/` — Clean redirect to `https://modernroofing.net/` (`noindex, nofollow`)
- `/roof-replacement-in-los-angeles/`
- `/roof-repair-in-los-angeles/`
- `/roof-repair-san-jose/`
- `/roof-replacement-san-jose/`
- `/thank-you/` *(conversion trigger page for Google Ads)*

## Tracking & Forms Preserved
- **Google Tag Manager:** `GTM-P3M8T9ZS` (head script + body `<noscript>` iframe)
- **CallRail Dynamic Number Insertion:** `//cdn.callrail.com/companies/391149280/7ad574dbd69783028bce/12/swap.js`
- **LeadForms (all 4 LPs):** `https://api.useleadbot.com/lead-bots/get-pixel-script.js` + `.leadforms-embd-form`

## Cloudflare Pages Settings
- **Framework preset:** Astro
- **Build command:** `npm run build`
- **Output directory:** `dist`
- **Custom domain:** `lp.modernroofing.net`
- **Security headers:** configured in `public/_headers` (`noindex, nofollow`, HSTS, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, 1-year immutable cache for `/assets/*`).

## Local Development
```bash
npm install
npm run dev
npm run build
```
