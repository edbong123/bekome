# Become: home page draft (v1)

Static HTML, no build step. Visual system and scroll motion ported from the 21st Century Flight School V4 mockup.

## Run locally

```bash
python3 -m http.server 8000
```

Open http://localhost:8000

## Structure

Hero, proof strip, skill cards, problem (rotating word), solution chapters, pinned loop diagram, proven live, three parts, results tabs, paired stories, for coaches, closing CTA. Copy follows the "Become: Website Narrative" doc.

## Motion

All motion is in one scroll loop at the bottom of `index.html`: smoothed scroll, sticky stages, scale and blur transitions, parallax (`data-par`), reveal on scroll (`data-rv`), count-up stats (`data-count`). Respects `prefers-reduced-motion`.

## Before launch

- Replace copy marked PLACEHOLDER with Bekome's real positioning.
- Replace gradient placeholders (`.art-a` to `.art-d`) with real photography or video.
- Hook the signup form to a real list.
