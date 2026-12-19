# Apex Tree Service website (preliminary)

Static one-page site. No build step. Push this folder's contents to the repo root.

## Files
- index.html: the home page (CSS and JS inline)
- storm-damage.html, tree-removal.html, stump-grinding.html: focused landing pages
- book.html: Book a free consult (pick a service, day and time of day; request is emailed to Apxtree@outlook.com through FormSubmit)
- logo-mark.png, logo-word.png: header logo
- logo-cut.webp: large logo (hero and footer)
- hero-forest.jpg: hero background
- hero-drone.mp4, hero-poster.jpg: drone clip behind the info strip
- forest-light.jpg: service area background
- favicon.png, apple-touch-icon.png: browser and phone icons
- compliance-notes.md: accessibility notes

## Booking page settings (top of the script in book.html)
- `CLOSED_DAYS`: days to hide, 0 = Sunday ... 6 = Saturday. Example: `[0]` hides Sundays.
- `DAYS_AHEAD`: how many days to show (default 14).
- `WINDOWS`: the time-of-day choices.
- Requests are not confirmed automatically. The owner gets an email and calls or texts to confirm.

## Form email activation (one time)
The first time any form on the live site is sent, FormSubmit emails Apxtree@outlook.com an activation link. Click it once; after that every request arrives in that inbox. Free, no account.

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
