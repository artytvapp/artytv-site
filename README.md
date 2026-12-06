@~/development/dev-practices/doc-conventions.md

# artytv.app: Arty's website

**Version:** 1.8 — Last updated 2026-12-06

The marketing site for Arty ("Arty – Art for Your TV"), to be published at `https://artytv.app` (decisions.md R3.65 in
the artyv2 repo). It gives App Store Connect its support and privacy policy addresses and is the page to send people
in the art community to. Plain static HTML and one stylesheet: no scripts, no web fonts, no cookies, no analytics,
nothing loaded from another site (in keeping with "Data Not Collected", R3.38).

This repo is separate from artyv2 on purpose: artyv2 is private and holds personal details, and this one is meant to
be public. Nothing here may name a person, a house, a host or an email address that the owner has not chosen to publish.

## Pages

The site is the `docs/` folder, which GitHub Pages serves from `main` (`docs/CNAME` names artytv.app;
`docs/.nojekyll` serves the files as they are). This README is not published.


| Address | File |
|---|---|
| `/` | `docs/index.html`: what Arty is, the frames, the companion, privacy, the sources and the not-affiliated line |
| `/support/` | `docs/support/index.html`: contact and questions and answers |
| `/privacy/` | `docs/privacy/index.html`: the privacy policy |
| `/fr/`, `/fr/support/`, `/fr/privacy/` | the same in French, with the apps' own French names for screens and buttons |
| `/videos/video1-private-collection.mp4`, `/videos/video2-household-sharing.mp4` | the two videos for App Review (a Mac serving a private collection; household sharing), linked from the review notes, not from the pages. The owner chose to show the Arty's name and the Mac's name in them. |

App Store Connect: marketing URL `https://artytv.app/`, support URL `https://artytv.app/support/`, privacy policy URL
`https://artytv.app/privacy/`.

## Before publishing

Nothing is left to fill. The privacy policy does not name the developer (the App Store page does); to name them,
change that sentence in both languages. Its date is the day it was published; change it with any change to the
policy.

The contact address is `support@artytv.app` (support and privacy pages, both languages). It works only once mail for
the domain is forwarded to a real mailbox (most registrars offer free forwarding; a .app domain needs no HTTPS for mail).

## Hosting

GitHub Pages, repo `artytvapp/artytv-site` (public, GitHub account `artytvapp`), branch `main`, folder `/docs`,
custom domain artytv.app; first built 2026-12-03. DNS is at Namecheap (the registrar). The records GitHub needs:

| Type | Host | Value |
|---|---|---|
| A | `@` | 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 (four records) |
| AAAA | `@` | 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153 (four records) |
| CNAME | `www` | `artytvapp.github.io.` |

Namecheap's own parking records (`@` URL Redirect, `www` CNAME `parkingpage.namecheap.com`) are removed. Its mail
forwarding (MX `eforward*.registrar-servers.com`) stays: support@artytv.app is forwarded there. The certificate (Let's Encrypt, for
artytv.app and www.artytv.app, renewed by GitHub) was issued 2026-12-03 and Enforce HTTPS is on; `www` redirects to
the bare domain. Browsers always use HTTPS for `.app`.

artytv.app is a **verified domain** of the artytvapp account (its Settings › Pages, 2026-12-03), so no other GitHub
account can publish under it. That needs the TXT record `_github-pages-challenge-artytvapp` at Namecheap to stay. When the app is live, replace the "Coming soon to the App Store" line with Apple's App
Store badge and the app's link (Apple's marketing guidelines apply to the badge).

Facts on the pages follow the 1.0 builds (TV 19, companion 16) and app-store/listing.md 1.1 in artyv2. Change them
together.

## Preview

```bash
/usr/bin/python3 -m http.server 8766 --bind 127.0.0.1 --directory ~/development/artytv-site/docs
```

Then open `http://localhost:8766/`. Links are root-relative, so opening the files directly does not work.

## Pictures

`docs/img/` holds framed works from Arty's starter gallery (artyv2 `Assets/starter/gallery`, converted to 1600-pixel JPEG
with `sips`), as the Apple TV shows them; every one is CC0 from its museum:

| File | Work | Source |
|---|---|---|
| `bedroom.jpg` | Vincent van Gogh, *The Bedroom*, 1889 (Classic) | Art Institute of Chicago |
| `wave-classic.jpg`, `wave-modern.jpg`, `wave-none.jpg` | Katsushika Hokusai, *The Great Wave off Kanagawa*, 1830/33 | Art Institute of Chicago |
| `water-lilies.jpg` | Claude Monet, *Water Lilies*, 1906 (Modern) | Art Institute of Chicago |
| `grande-jatte.jpg` | Georges Seurat, *A Sunday on La Grande Jatte — 1884*, 1884–86 (Classic) | Art Institute of Chicago |
| `parasol.jpg` | Claude Monet, *Woman with a Parasol*, 1875 (Classic) | National Gallery of Art, Washington |

`icon.png` and `favicon.png` are the app's icon (artyv2 `Apps/Arty/Arty/Assets.xcassets/AppIcon.appiconset/ios-1024.png`).

## Version History

| Version | Date | Changes |
|---|---|---|
| 1.0 | 2026-12-03 | First version (the domain chosen 2026-12-03): home, support and privacy pages in English and French; three places left to fill. |
| 1.1 | 2026-12-03 | The contact address is support@artytv.app, on the support and privacy pages in both languages; two places left to fill. |
| 1.2 | 2026-12-03 | The site moved into `docs/` for GitHub Pages (the host chosen), with `CNAME` and `.nojekyll`; commits by GitHub's no-reply address. |
| 1.3 | 2026-12-03 | Published: the privacy policy dated 3 December 2026 and naming no developer; nothing left to fill. |
| 1.4 | 2026-12-03 | Hosting: GitHub Pages from `artytvapp/artytv-site`, `/docs`, artytv.app; the DNS records for Namecheap. |
| 1.5 | 2026-12-03 | Live at https://artytv.app: DNS set at Namecheap, the certificate issued, Enforce HTTPS on. |
| 1.6 | 2026-12-03 | artytv.app verified for the artytvapp account (TXT record at Namecheap). |
| 1.7 | 2026-12-05 | The two App Review videos in `docs/videos/` (9.7 MB and 2.5 MB). |
| 1.8 | 2026-12-06 | `appstore/apple-tv-privacy-policy-fr.txt`: the French privacy policy as plain text for App Store Connect's Apple TV Privacy Policy field (French), from `docs/fr/privacy/`. |
