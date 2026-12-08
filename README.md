# marble

3D interactive website for **A1 Granite & Marble Ltd.** — custom granite, marble, quartz & quartzite countertops (Calgary · Edmonton · Red Deer · Saskatoon).

## Features
- 3D CSS stone-slab orbit hero (drag to throw, scroll to spin, click to open, grid mode, category filters)
- Search across 75 stones
- 3D countertop island visualizer (stone, edge profile, cabinet colour)
- Samples shortlist + quote request by email
- Showrooms, reviews, services — fully responsive

## Run locally
```bash
node server.js
```
Then open http://localhost:5173 (or set `PORT=xxxx`).

## Honeyman (`honeyman/`)

Honey-pour hero + full brand site for Honeyman, with content taken from honeyman.in and honeymanstore.com.

```
node server.js   →   http://localhost:5173/honeyman/
```

- `honeyman/index.html`: one file, vanilla JS + WebGL. The pour video is drawn into a canvas and recoloured per variety (Multiflower / Acacia / Black Forest). The original jar wordmark is painted over with a "Honeyman" sticker that follows the label as it slides into place.
- Debug: `?t=6.4` freezes the video at that time; add `&nolabel` to see the raw frame.
- `honeyman/assets/`: the pour video plus Honeyman logo and photos.
