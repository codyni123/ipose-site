# ipose-site

Marketing, support and privacy site for the ipose iOS app (App Store Connect app 6818018078,
source in the private `codyni123/ipose` repo). Plain HTML and CSS, no build step,
hosted on GitHub Pages from `main`. Every page carries the Google Analytics tag for the "iPose site"
property (`G-VQZQWN9GX7`); copy it into the `<head>` of any new page.

- Home: https://codyni123.github.io/ipose-site/ (App Store "Marketing URL")
- Support: https://codyni123.github.io/ipose-site/support/ (App Store "Support URL")
- Privacy: https://codyni123.github.io/ipose-site/privacy/ (App Store "Privacy Policy URL", and the
  app's Profile and paywall links)

## Editing

Edit, commit, push `main`; Pages redeploys in about a minute. Paths are relative so the site works
under `/ipose-site/` and locally (`python3 -m http.server` from this folder); only `404.html`
uses absolute `/ipose-site/` paths.

- The layout is the family's (Red 10, Cardful, Liar's Dice): sticky nav with "Get the app", a
  statement beside a framed phone, staged tiles, one dark band, a screens rail, questions, a closing
  badge. The colours are the app's: Paper in light mode, Graphite in dark (`style.css` tokens), the
  system font, monochrome, and green only for "right".
- Copy follows the app's voice: short, sentence case, lowercase "ipose", no em dashes. Only claim
  what the version on the App Store does, and give no totals of poses or framings (they date); what's
  free (43 poses, 16 framings, 13 shot ideas, 18 layouts, 3 picks a day) is fine. The questions are in `index.html` twice, on the
  page and in its JSON-LD: change both.
- `img/film/coach.mp4` is the picture in the hero's phone, made in the app repo with
  `scripts/store_film.sh film site out.mp4`; `poster`, `too-high` and `just-right` are its stills at
  4.9, 12.9 and 16.9 s (`scripts/store_film.sh site 4.9,12.9,16.9 dir`). The script at the end of
  `index.html` follows its clock: three people, six seconds each. `camera.webp` is a capture of the
  hand-over camera with the picture blacked out.
- `img/poses/*-l.webp` and `*-d.webp` are the app's own pose pictures (light and dark).
- `img/shots/` (screens of 1.0.2, light and dark), `img/ideas/` (the app's shot idea pictures) and
  `img/film/camera.webp` come from the app repo: `scripts/listing_screens.sh iphone home people food
  idea old-street` captures the screens, then `scripts/site_pictures.py ~/Developer/ipose-site` writes
  them here. After a release, run both and check the captions still match. Never show the
  simulator's drawn plaza or its stand-in person.
- The words over the hero's film and in the first tile are the hand-over camera's own ("Hold the
  phone lower", "Hold still"): `App/Session/HandOver.swift`. Handed over, the camera takes three
  photos and draws no outline on the person; the outline and the two marks belong to the full guide.
- Motion is small and plays once: the film, the hero's two floating cards, reveal on scroll, one short
  scene per tile, the shot ideas easing into place, the corners on the before and after, and a lift under the pointer. The script adds
  `.in` when something scrolls into view; the scenes are "Small motions" in `style.css`. All of it is
  off under `prefers-reduced-motion`.
- `img/appstore-badge.svg` is Apple's official badge artwork: don't restyle it.
- The support email is a `mailto:` link, never visible text.
- The policy's "This website" section covers Google Analytics and GitHub Pages. Update it if a tracker is
  added, removed or moved. The app itself has no analytics, and the policy says so separately.
- Keep the privacy policy in step with the app's App Privacy answers (Data Not Collected) and
  `App/Resources/PrivacyInfo.xcprivacy`. If the app ever collects anything, this page changes first.
- `google4733d915db45d4de.html` and the `google-site-verification` meta tag are Search Console
  ownership proofs; don't delete them.
