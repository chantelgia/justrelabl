# Relabl — landing & support site

Static site for **justrelabl.com**. No build step, no dependencies — just HTML + CSS.

## Files
- `index.html` — landing page (hero, features, "private by default", support + FAQ)
- `privacy.html` — Privacy Policy (App Store Privacy Policy URL)
- `terms.html` — Terms of Use
- `styles.css` — shared styles (brand palette, Fraunces + Inter fonts via Google Fonts)

## Preview locally
Open `index.html` in any browser, or serve the folder:
```
cd site && python3 -m http.server 8080
```
then visit http://localhost:8080

## Deploy (pick one)
- **Netlify / Vercel / Cloudflare Pages** — drag-and-drop the `site/` folder, then point the `justrelabl.com` DNS at it. Easiest, free, HTTPS included.
- **GitHub Pages** — push `site/` to a repo, enable Pages, add the custom domain.
- **Porkbun static hosting** — upload these files; set the domain's A/CNAME records per Porkbun's instructions.

## Before go-live
- Set up **email forwarding** so `support@justrelabl.com` reaches a real inbox (Porkbun offers free forwarding).
- The "Coming soon" badge becomes a real **App Store** link once the app is live.
- URLs used by App Store Connect: Marketing `https://justrelabl.com`, Support `https://justrelabl.com/#support`, Privacy `https://justrelabl.com/privacy.html`.
