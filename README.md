# Apex Tree Service website (preliminary)

Static one-page site. No build step. Push this folder's contents to the repo root.

## Files
- index.html: the whole page (CSS and JS inline)
- logo-mark.png, logo-word.png: header logo
- logo-cut.webp: large logo (hero and footer)
- hero-forest.jpg: hero background
- hero-drone.mp4, hero-poster.jpg: drone clip behind the info strip
- forest-light.jpg: service area background
- favicon.png, apple-touch-icon.png: browser and phone icons
- compliance-notes.md: accessibility notes

## Quick edits inside index.html
- Phone: search `PHONE=` (also in the tel: links, `tel:+17152095645`)
- Social links: search `const socials=` and paste each profile URL into `"url":""`
- Service ZIP/area wording: search `Serving Wisconsin`

## GitHub Pages + GoDaddy domain (when the domain is ready)
1. Repo Settings > Pages > Deploy from branch `main`, folder `/ (root)`.
2. Add a file named `CNAME` containing only the domain, for example `www.yourdomain.com`.
3. In GoDaddy DNS:
   - CNAME record: host `www` pointing to `<github-username>.github.io`
   - A records for `@` pointing to 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
4. Back in Pages settings, tick Enforce HTTPS once the certificate is issued.

Stock media: forest photos and drone clip from Pexels (free license). Replace with Apex footage when available.
