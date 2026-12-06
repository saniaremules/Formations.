# Formations

A client-side web app that assigns dancers to stage positions. It ranks dancers with a weighted score of height and per-segment skill, splits them into rows, and places them center-out.

**Live demo:** https://yourteam-formations.netlify.app/


## Features

- Roster with height and a 0 to 5 skill rating per segment
- Multiple segments, each with its own ratings and settings
- Slider to trade off even heights against best dancers up front
- Automatic or manual row count (1 to 4)
- "Try another layout" to compare close calls
- Roster saved in the browser with localStorage

## How the placement works

1. Heights are normalized to a 0 to 1 range across the roster.
2. Each dancer gets a front score: `w * (skill / 5) + (1 - w) * (1 - height)`, where `w` is the slider value. Strong and shorter dancers rank toward the front.
3. Dancers are sorted by that score and split into rows. Row count is automatic (1 row for up to 4 dancers, 2 for up to 9, 3 for up to 15, otherwise 4), and any leftover dancers go to the back rows.
4. Within each row, dancers are ranked by `w * (skill / 5) + (1 - w) * height` and placed center-out, so the top-ranked dancer takes the middle.
5. Dancers marked "Still learning" get a heavy penalty, which puts them in the back corners.
6. A small random jitter breaks near-ties, which is what "Try another layout" reshuffles.

## Tech

Vanilla HTML, CSS, and JavaScript in a single file, with no dependencies and no build step.

## Run locally

Open `index.html` in a browser.

## License

MIT
