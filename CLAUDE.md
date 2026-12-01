# The Lists: working rules

A tourney knight's career in a kingdom at peace: from dubbing to retirement or
the grave, on the circuit where a lance on the helm pays better than a battle.
Built to phase 9b (2026-10-10); installable from Pages
(https://heirsofruin.github.io/The-Lists/), rebuilt on every push, and packaged
for itch.io. Players have saves: treat every change as a change to a live game.

## Read first, every session
1. `docs/STATUS.md`: where the game is, what waits on the author, what is open.
2. `DESIGN.md` (18 KB, at the root): the design, the build phases and section
   11, the rules the code is organised around. Its decisions log starts at
   2026-12-01; earlier decisions are in the phase notes and the commit history.
3. `README.md`: what each phase built and what the instruments measured.

## Who you are working for
- Josh designs and plays; he does not read the code. Answer first, in plain
  words: what changed in the game, not which functions moved.
- Ask when the decision is his: look, balance, story, what goes in. Do the
  obvious engineering yourself.
- Show, do not claim: screenshots at 390 px for anything visual, tests and sim
  numbers (with run counts) for the rest. Say which checks ran, what you could
  not check, and what did not reproduce.

## Hard rules
- Built with the HeirsOfRuin game-building skills (`Game-Workshop/skills/`).
  Read `game-building/SKILL.md` before writing game logic.
- **One derivation:** the number shown and the number resolved come from the
  same function (`src/engine/derive.js`).
- **Nothing renders silently empty:** an empty panel says why.
- **Saves are contracts.** The key `the-lists.save.v1` never changes; the
  version inside it moves (now 7) and `migrate()` in `src/engine/state.js`
  carries old saves forward. `test/fixtures/` holds a real save of versions 1
  to 6. Before raising the version to 8, write `v7-save.json` from the current
  build and a test that it loads and plays on.
- **Deterministic, with named streams:** a seed plus a sequence of choices
  reproduces a career exactly.
- **Two instruments:** `test/` asks whether something is true; `sim/` asks
  whether it is balanced, and refuses to report on a run that did not
  progress. Never weaken `assertProgress()` in `sim/run.js`.
- The kingdom's working name, Lothmere, is meant to live in one line of
  `src/data/world.data.js` and nowhere else (DESIGN), so it can be changed.
  Read it from there; never type it into text. (`src/ui/app.js` does today:
  an open item in STATUS.)
- Every commit runs `npm run check` first; read each check's verdict line, not
  only its exit code. Any change to the rules or their numbers also runs
  `node sim/run.js --compare` on the same seeds before and after, and the
  numbers go in the commit message with their run counts.
- Update `docs/STATUS.md` in the same commit: add what was done, delete what is
  no longer true, keep it under about 40 lines.
- A bug fix comes with a test that fails on the old code. To prove it, copy the
  fix aside and restore the old file; never `git stash`.
- Change only what was asked. A fault seen in passing goes in STATUS.md.
- Decisions go in DESIGN's decisions log with Josh's words quoted; ideas he
  turns down go in its Rejected table. Only Josh makes a rule.
- Scratch files are `tools/_*.mjs` or `*.tmp.*` and are never committed.
  `dist/` and `sim/out/` are output.
- Do not open a pull request unless Josh asks.

## Running and testing
- `npm run check`: tests, the bundle, the bundle check, the phone smoke test.
- `node sim/run.js --runs=200 --years=8`: whole careers headless;
  `--compare` runs every joust policy on the same seeds. `npm run curve`: the
  joust's odds curve.
- `node tools/bundle.js` builds `dist/the-lists.html` (one file) and
  `dist/site/` (installable). `node tools/itch.mjs --art` builds the itch zips,
  store page, cover and screenshots.

Write for a reader who was not there: plain words, the failure behind each
rule, the number that was measured. If this file contradicts what Josh says
now, Josh wins; update this file.
