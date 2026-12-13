# liquidity.vtt-tech.com: product page

Static site for GitHub Pages: `index.html` (built from `index.src.html` with the recorded replay inlined), `assets/` (logo and blurred report thumbnails), `CNAME` (liquidity.vtt-tech.com) and `.nojekyll`. Sample reports are not published; visitors request them by e-mail.

## Publish

1. GitHub: new public repository (e.g. `liquidity-site`) in the Viscous Time Technologies account; upload every file of this folder (including `CNAME` and `.nojekyll`).
2. Repository Settings, Pages: Source "Deploy from a branch", branch `main`, folder `/ (root)`. Custom domain: `liquidity.vtt-tech.com`.
3. GoDaddy, DNS of vtt-tech.com: add a **CNAME** record, name `liquidity`, value `<github-account>.github.io` (the same value as the `maritime` record).
4. When GitHub shows the DNS check as successful (minutes to a few hours), tick **Enforce HTTPS**.

The page links to the trial site (trial.liquidity.vtt-tech.com, with its terms and privacy notice), so publish the trial server first or at the same time. The trial request form opens the visitor's e-mail program addressed to info.liquidity@vtt-tech.com, so that mailbox should exist before the page goes live.
