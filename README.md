# Demo — hoodie rail

A single-page streetwear hero: ten hoodies hang edge-on on a chrome rail in real CSS 3D, swing round to face you on hover, and lift into a detail view (with a spotlight) when clicked.

**Live:** https://nazarmalevic-bot.github.io/Clothes-website/

![Preview](assets/preview.png)

## What's inside

- `index.html` — the whole site in one file: HTML, CSS and JavaScript inline, no framework and no build step. The hoodie images are embedded in it.
- `assets/hoodies-sheet.png` — the transparent hoodie sprite sheet the page uses (kept here as the source image).

Effects (ported to plain JavaScript from React Bits):
- **TechText** on the "Demo" logo — hover a letter to see its outline, drag letters anywhere, click to kick them.
- **FluxLines** — animated glowing lines in the background that curl around the cursor.
- **LightRays** — a spotlight that switches on over the opened hoodie.

## Controls

- Hover the rail, or use ← / →, to face a hoodie. Enter or click opens it.
- In the detail view: ← / → to browse, Esc or Close to put it back.
- On phones (portrait) the page switches to a tall layout: swipe left/right to browse, tap the hoodie in the middle to open it, swipe in the detail view to page through. The background effects render at lower resolution to save battery.

![Phone layout](assets/mobile-preview.png)

## Run locally

Open `index.html` in a browser. Fonts load from Google Fonts.
