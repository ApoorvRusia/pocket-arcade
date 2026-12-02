# Pocket Arcade

Little arcade games that run right in your browser — no install, no ads, no accounts. Just open the link and play, on any phone or desktop.

**Play now:** https://apoorvrusia.github.io/pocket-arcade/

## Games

| Game | Status | What it is |
|------|--------|------------|
| 🎲 **Dice** | ✅ Playable | A real 3D dice throw. Tap anywhere and the dice tumble in with spin, bounces and ghost trails, then settle — the result is read from whichever face lands on top, never pre-chosen. One die or two; doubles get confetti. |
| ✊ **Rock Paper Scissors** | ✅ Playable | Championship rounds on the wooden table — glossy sprite hands pump in from the sides, reveal with a spring, winner glows, loser recoils. Score cards, move bubbles, arena shake. |
| 🪙 **Coin Flip** | ✅ Playable | A glossy 3D coin that spins with real angular velocity + friction, arcs through the air and lands on whichever face the rotation ends on. Heads/tails counters, streak flame, best-streak trophy. |
| 🃏 **Memory Match** | ✅ Playable | Flip the cards, find the pairs — 6 or 8 pairs, moves + timer + best time, confetti on the win. |

## How it works

- Plain static HTML/CSS/JS — one page per game, plus a hub page that links them together.
- No frameworks, no build step, no external requests: system fonts only, everything self-contained.
- The dice are a true 3D cube simulation (quaternion tumble with friction, orthographic projection, settle-snap to the nearest face-up pose). The same math powers the Android version; a 60,000-throw simulation confirms every face lands ~16.7% of the time.
- Sound is synthesized in-browser with WebAudio — no audio files.
- Add the hub page to your phone's home screen for an app-like icon.

New games land here one at a time — each one gets its own page and a card on the hub.
