# app.familyverse.co

Static site for production of FamilyVerse, served by GitHub Pages at
https://app.familyverse.co.

It exists so that invitation links (`https://app.familyverse.co/invite?token=…`)
open the installed FamilyVerse app on iOS and Android:

| File | Purpose |
|---|---|
| `.well-known/apple-app-site-association` | iOS universal links (team `3MQ6GBARG5`, app `co.familyverse.app`, path `/invite`) |
| `.well-known/assetlinks.json` | Android App Links (package `co.familyverse.app`, signing-key SHA-256) |
| `invite.html` | Shown at `/invite` when the app isn't installed |
| `index.html` | Public website: what FamilyVerse does, for whom, privacy, FAQ (store links in `STORE_LINKS`) |
| `terms.html`, `privacy.html`, `legal.css` | Terms of service and Privacy policy, served at `/terms` and `/privacy` (linked from the app's Settings) |
| `security.html` | Security page at `/security`: how data is protected, tips, reporting a vulnerability |
| `.well-known/security.txt` | Security contact for researchers (RFC 9116); renew `Expires` before 2027-12-01 |
| `404.html`, `logo.png`, `favicon.png` | Error page and images |
| `CNAME` | Custom domain for GitHub Pages |
| `.nojekyll` | Stops GitHub Pages skipping the `.well-known` folder |

Generated from `hosting/` in the FamilyVerse app repository; make changes
there and copy them here, so the sites stay identical.

## At launch

- `index.html`, `terms.html` and `privacy.html` carry
  `<meta name="robots" content="noindex, nofollow">` so search engines leave
  the site out until the app is published. Remove that line (and its comment)
  from the three pages. Keep it on `invite.html` and `404.html`.
- Fill in `STORE_LINKS` in both `index.html` and `invite.html`.
- Replace the highlighted placeholders in `terms.html` and `privacy.html`.
