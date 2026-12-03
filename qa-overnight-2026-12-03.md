# Pocket Arcade — Overnight QA Sweep, 2026-12-03

Run: scheduled job `pocket-arcade-overnight-qa`, started Thu 2026-12-03 02:05 PST.
Scope: hub `index.html` + all 49 games at https://apoorvrusia.github.io/pocket-arcade/<id>.html
Method: (1) static pass — `node --check` on every extracted script, missing-ID check, strict-mode landmine scan; (2) live browser play-through of all 50 pages (2:05–2:26 AM PST, 20m); (3) fixes committed + pushed to `main`, Pages verified by marker grep; (4) browser re-verification of fixed games (results appended below).

## Static pass (all 50 files)
- `node --check`: clean on every script in every file.
- Missing element IDs (getElementById/querySelector refs vs HTML ids): none.
- Strict-mode landmines: no top-level `var history/length/top/...` declarations remain. Function-scoped `var self/name/top` (dice, senet, snakes, stack, tambola, ur, yut) are safe locals, not window clashes.
- Live HTTP check: all 50 URLs return 200. Hub lists all 49 games; every hub id has a matching file.
- 2048 + Mahjong `moveHistory` fix (commits c789328, 48db358) confirmed live (marker grep) and in browser.

## Browser sweep verdicts — 46 PASS, 3 PARTIAL, 0 FAIL

### PASS (46)
index (hub: 49 cards, Origin filter India→7, Clear-all restores 49, card nav OK) · dice · rps · coin · memory · whack · fruit · reaction (2065ms) · simon (Level 2) · guess · colormatch · slider · snake (fruit visible vector-drawn, pause OK) · 2048* · breakout · stack · slots · wheel · snakes · ludo · carrom* · tambola · chidiya · raja · lagori · mahjong (47 pairs, hint+match OK) · tangram* · checkers · huaquan · pachinko · karuta* · kendama (Big Cup 100, no regression) · yut · tuho · mancala · achi · backgammon · ur · senet · shutbox · molkky · reversi · connect4 · dominoes · loteria · liarsdice · cornhole
(* = passed with a noted issue, fixed below)

### PARTIAL (3) → fixed
1. **balloon** — subtitle rendered on top of the title; deep-sag string lights crossed both.
2. **tictactoe** — player X mark (✕ U+2715) rendered as tofu/missing glyph.
3. **jianzi** — no kick could be landed in 4 runs (fall too fast / window too strict); title behind lights.

### Noted on PASS games → fixed
- **tangram** — board blank on very first paint; only rendered after RESET.
- **karuta / 2048 / carrom** — titles behind deep-sag string lights (worst cases).
- **fruit** — browser note claimed hub card says "Fruit Slice"; verified live hub already says "Fruit Catch" (matches page). Misread, no change needed.

## Bugs found, fixes, commits

| Game | Bug | Fix | Commit |
|---|---|---|---|
| balloon | `.helpHint` was in-flow at body top, overlapping the fixed title; lights used deep sag (`y0=4+s*22, sag=16+s*6`) crossing the title | Title `top:14→34px`; hint made fixed at `top:64px` below title; lights switched to shallow kendama pattern (`y0=-2+s*10, sag=7+s*3`) | dd00273 |
| tictactoe | X mark `✕` (U+2715) and O `◯` (U+25EF) can render as tofu boxes depending on font | Marks + score pills now use plain `X`/`O` letters (always available) | 38e1c43 |
| jianzi | Shuttlecock fell top-to-floor in ~0.75s; 78px kick radius too strict to land a kick | Gravity 620→540; opening toss `vy -120→-260` (arcs up first); kick radius 78→95px; title `margin-top 14→36px` (below lights) | 66c6862 |
| tangram | Init order bug: `resize()` called `draw()` before `loadShape()` created pieces → `pieces[a].locked` TypeError halted the script before `loadShape(0)` ran; board stayed blank until RESET | Init order swapped to `loadShape(0); resize();` + null-guard in draw() sort | 594d54d |
| karuta | Title behind deep-sag lights, barely visible | Shallow lights; title `margin-top 14→36px`; added kendama-style dark drop-shadow for readability | 4eba965 |
| 2048 | Title small, partially behind lights/score pills | Shallow lights; title `margin-top 16→36px` | 4eba965 |
| carrom | Deep-sag lights crossed fixed title | Shallow lights; title `top:14→34px` | 4eba965 |

All fixes: `node --check` clean after edit; pushed to `main` (48db358..4eba965, 5 commits); GitHub Pages verified live by fix-marker grep (7/7 files).

## Re-verification (browser, after fix) — 7/7 PASS (2:29–2:32 AM PST)
- balloon: title + subtitle readable, no overlap; lights above title; popped balloons, Score 0→1.
- tictactoe: center X renders as clear blue letter X; CPU O clear orange letter O.
- jianzi: title readable; kicks landed — Kicks reached 2 (Best 2).
- tangram: 7 pieces + Square silhouette render on first load, no RESET needed; drag works.
- karuta: title readable; clue→Crab tap, Score 120, Round 2/10.
- 2048: title readable; ArrowDown merged two 2s into 4, Score 4.
- carrom: title readable; striker flick registered, Shots 1.

## Not fixed / not verified
- String-lights wire still crosses the top area on other pages, but titles were readable on all except the worst cases fixed above; left as-is per minimal-fix rule.
- Device rendering (Pixel 10 Pro XL) not tested in this run — server browser only. Apoorv's phone remains ground truth, esp. for tictactoe marks and title readability.
- Total commits this run: 5 fix commits (dd00273, 38e1c43, 66c6862, 594d54d, 4eba965) + this QA log.
