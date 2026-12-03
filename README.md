@~/development/dev-practices/doc-conventions.md

# artytv.app: Arty's website

**Version:** 1.3 — Last updated 2026-12-03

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

App Store Connect: marketing URL `https://artytv.app/`, support URL `https://artytv.app/support/`, privacy policy URL
`https://artytv.app/privacy/`.

## Before publishing

Nothing is left to fill. The privacy policy does not name the developer (the App Store page does); to name them,
change that sentence in both languages. Its date is the day it was published; change it with any change to the
policy.

The contact address is `support@artytv.app` (support and privacy pages, both languages). It works only once mail for
the domain is forwarded to a real mailbox (most registrars offer free forwarding; a .app domain needs no HTTPS for mail).

Then: register artytv.app (the owner), set up the mail forwarding, choose the host (GitHub Pages from a public repo, or Cloudflare Pages; both free and
both serve HTTPS, which a `.app` domain requires), point the domain at it. When the app is live, replace the "Coming
soon to the App Store" line with Apple's App Store badge and the app's link (Apple's marketing guidelines apply to the
badge).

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
