# History

Details of finished roadmap items, newest first. The items themselves are in ROADMAP.md and ROADMAP-done.md.

## Cloudflare Web Analytics live since 2026-10-28

Cloudflare Web Analytics live since deploy day 2026-10-28 (`cf-analytics.js` loads on the live site)

## Cloudflare Web Analytics added; GoatCounter removed, so there is one counter

Cloudflare Web Analytics (2026-10-28, committed, not pushed yet): `app/public/cf-analytics.js` (loaded from `app/index.html`) starts the cookieless counter after page load, on fmimporter.netlify.app and seljenes.no only; CSP allows it. GoatCounter removed (script tag and its CSP entries), so there is one counter like on the other sites
