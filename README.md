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
| `index.html`, `404.html`, `logo.png`, `favicon.png` | Simple landing and error pages |
| `CNAME` | Custom domain for GitHub Pages |
| `.nojekyll` | Stops GitHub Pages skipping the `.well-known` folder |

Generated from `hosting/` in the FamilyVerse app repository; make changes
there and copy them here, so the three sites stay identical.
