# Azri Flashcards — Landing Page

Source for [azri.app](https://azri.app), the marketing site for **Azri Flashcards** — a calm, iOS-first flashcard app with FSRS spaced repetition, AI deck generation from photos/PDFs, and cloud sync.

App Store: <https://apps.apple.com/app/azri-flashcards/id1625870857>

## Screenshots

<p align="center">
  <img src="landing/assets/screen-queue.webp"    alt="Today's queue"        width="180" />
  <img src="landing/assets/screen-deck.webp"     alt="Review session"       width="180" />
  <img src="landing/assets/screen-generate.webp" alt="Generate with AI"     width="180" />
  <img src="landing/assets/screen-newcard.webp"  alt="Create a card"        width="180" />
</p>
<p align="center">
  <img src="landing/assets/screen-review.webp"   alt="Study modes"          width="180" />
  <img src="landing/assets/screen-quiz.webp"     alt="Quiz mode"            width="180" />
  <img src="landing/assets/screen-share.webp"    alt="Share a deck"         width="180" />
  <img src="landing/assets/screen-library.webp"  alt="Library"              width="180" />
</p>

## Stack

Single static HTML page. No build step, no framework.

- **Hosting:** Firebase Hosting (`simpleanki` site in the `simple-anki-166ea` project)
- **Analytics:** Firebase Analytics / GA4
- **Assets:** WebP for screenshots (1200px wide, q=82), PNG for favicon/icon
- **Fonts:** Inter via Google Fonts (preconnect + display=swap)

## Layout

```
AzriApp/
├── landing/                  # what Firebase serves
│   ├── index.html            # the whole page (HTML + inline CSS + inline JS)
│   ├── og.html               # template for generating the 1200×630 OG image
│   ├── robots.txt
│   ├── sitemap.xml
│   └── assets/
│       ├── app-icon.png
│       ├── og-image.jpg      # generated from og.html via headless Chrome
│       └── screen-*.webp     # product screenshots
├── firebase.json             # hosting config
└── .firebaserc               # project binding
```

## Local preview

Any static server works. The simplest:

```bash
python3 -m http.server 4321 --directory landing
```

Then open <http://localhost:4321>.

## Deploy

```bash
firebase deploy --only hosting
```

Deploys to <https://simpleanki.web.app>, which serves the `azri.app` custom domain.

## Regenerate the OG image

The Open Graph share card is rendered from [`landing/og.html`](landing/og.html) via headless Chrome, then cropped and saved as `landing/assets/og-image.jpg`:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --hide-scrollbars \
  --force-device-scale-factor=1 --window-size=1200,700 \
  --screenshot=/tmp/og.png \
  "file://$PWD/landing/og.html"

sips --cropToHeightWidth 630 1200 /tmp/og.png --out /tmp/og-cropped.png
sips -s format jpeg -s formatOptions 88 /tmp/og-cropped.png \
  --out landing/assets/og-image.jpg
```

