# Bekome: home page draft

Static HTML, no build step. Visual system and scroll motion ported from the 21st Century Flight School V4 mockup.

## Run locally

```bash
python3 -m http.server 8000
```

Open http://localhost:8000

## Structure

Hero (night sky to clouds crossfade, twinkling stars), statement scene, 4 pinned chapters, value props over clouds, how it works, pinned horizontal paths track, animated stats, quote scene, email signup, closing CTA.

## Motion

All motion is in one scroll loop at the bottom of `index.html`: smoothed scroll, sticky stages, scale and blur transitions, parallax (`data-par`), reveal on scroll (`data-rv`), count-up stats (`data-count`). Respects `prefers-reduced-motion`.

## Before launch

- Replace copy marked PLACEHOLDER with Bekome's real positioning.
- Replace gradient placeholders (`.art-a` to `.art-d`) with real photography or video.
- Hook the signup form to a real list.
