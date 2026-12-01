# The Lists: status

What a new session needs before it starts. Updated in every commit: add what
was done, delete what is no longer true, keep it under about 40 lines (git
keeps the history).

## Where it is
Phase 9b built (2026-10-10): a lighter first hour (a quick start, creation's
numbers folded away, tabs that open as needed, a local joust in every new
career's first month). Installable from Pages, rebuilt on every push; itch
zips and store page by `tools/itch.mjs`. Save version 7.

## Waiting on the author
- Nothing. Josh, 2026-12-01: "They are being played online and may be updated
  in the future." No feature work is planned past phase 9b; a change comes
  from Josh, and every change protects players' saves.

## Open
- `.gitignore` lacks the scaffold's patterns: `tools/_*`, `*.tmp.*`, `out/`,
  `release/`. Add them before the next scratch script.
- `npm run check` runs no sim batch: a change that stops careers progressing
  would pass it. Consider adding `node sim/run.js --runs=50`.
- "Lothmere" is typed into player-facing text in `src/ui/app.js` (about line
  97, "the Book of Lothmere"), against DESIGN's rule that the name lives
  only in `src/data/world.data.js`. Renaming the kingdom would miss it.
- No decisions log before 2026-12-01: DESIGN's new table starts empty.

## Recently done (newest first)
- 2026-12-01: Josh's word on what comes next, in STATUS and the decisions log.
- 2026-12-01: this file, CLAUDE.md, a decisions log and Rejected table in DESIGN.
- 2026-10-26: Pages refuses an incomplete site and deploys only from the
  default branch; `npm run check`.
- 2026-10-10: phase 9b, a lighter first hour; phase 9a, the lists come alive;
  packaged for itch.io.
- 2026-10-01: phase 8, the hearth (save version 7, the v6 fixture).
