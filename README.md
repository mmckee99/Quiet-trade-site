# enterthequiettrade.com

The live site for **THE QUIET TRADE** by Marc J McKee (S&D Press, 30 March 2027).

Plain static HTML + CSS. No build step, no framework, no dependencies.

## How this deploys

This repository is the **single source of truth**. Netlify builds from `main`
automatically; `netlify.toml` tells it to publish the repo root with no build command.

Do not drag-and-drop deploy to Netlify any more. A manual deploy replaces the whole
site and leaves this repository behind, which is how the July 2026 snapshot drifted
five months out of date from what was actually live.

## Layout

| File | What |
|---|---|
| `index.html` | the whole front page, with inline CSS and JS — the interactive desk lives here |
| `styles.css` | shared styles for every other page |
| `chapter-one.html`, `chapter-two.html`, `prologue.html` | reading pages |
| `trade.html`, `archive.html`, `about.html`, `journal.html` | section pages |
| `archive-*.html` | the individual archive artifacts |
| `desk.jpg` / `.webp` / `@2x` | the hero photograph and its responsive variants |

## The signup

The form on `index.html` posts to **Kit** (form `10057798`) with double opt-in.
Confirming delivers Chapter Two. Do not replace this form with anything that lacks an
`action` — an earlier version returned false on submit and silently discarded addresses.

## The calibrate tool

The desk hotspots can be repositioned by eye. Add `?cal=1` to the URL to show the
calibrate button, then drag the boxes and copy the readout back into `index.html`.
It is hidden from ordinary visitors.
