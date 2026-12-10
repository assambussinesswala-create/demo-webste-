# Baghdadi Beef Yakhni Pulao – Website Demo

Static website (HTML + CSS + JS). No backend, database, API keys or build step.

## Folder structure
```
baghdadi-website/
├── index.html
├── README.md
└── assets/
    ├── new-arrivals.webp        (your New Arrivals banner)
    ├── beef-yakhni-pulao.webp   (your Beef Pulao photo)
    └── beef-haleem.webp, bombay-biryani.webp, fish-pulao.webp,
        gajar-ka-halwa.webp, lauki-ka-halwa.webp   (cropped from the banner for the menu cards)
```
Keep `index.html` and the `assets` folder side by side. File names are case-sensitive.

## Run locally
Double-click `index.html`.

## Deploy to Netlify
1. Go to app.netlify.com/drop
2. Drag the whole `baghdadi-website` folder onto the page.

## Deploy to Vercel
1. Create a new project at vercel.com/new (or upload the folder to a GitHub repo and import it).
2. Framework preset: **Other**. Build command: none. Output directory: leave empty.
3. Deploy.

## Remove the DEMO watermark
Open `index.html`, find near the bottom:
```js
const DEMO_MODE = true;
```
Change it to `false` – the diagonal watermark and "DEMO PREVIEW" badge disappear.

## Things to fill in later (not provided, so not invented)
- Prices (cards say "Contact for price")
- Closing time and opening days
- Better-resolution food photos (the supplied Beef Pulao photo is small; ask the owner for the original)
