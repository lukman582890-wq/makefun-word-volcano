# makefun-word-volcano

[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/lukman582890-wq/makefun-word-volcano/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/lukman582890-wq/makefun-word-volcano/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

**Word Volcano — Eruption Rush.** A fast anagram game played against a rising pool of lava letters. The volcano keeps erupting new letter tiles into your magma pool — type real words out of those tiles and vent them away before the pool overflows and everything blows.

## Rules

- Letters erupt into the pool one at a time. The pool holds **10 tiles max** — if a new letter arrives while the pool is full, the volcano erupts and the run ends.
- Type a word of **3+ letters** using only tiles in the pool, then press **Enter** to vent it. Those tiles leave the pool and you score points (Scrabble-style letter values).
- **Longer is stronger:** 5-letter words score ×1.5, 6-letter ×2, 7-letter ×2.5, 8+ ×3.
- **Steam Blast:** any word of 6+ letters also blasts away the oldest remaining tile in the pool, free of charge.
- **Obsidian tiles:** rare glowing purple tiles are worth **triple** their letter value.
- **Combos:** vent another word within 4 seconds of the last one to raise your combo multiplier (up to ×3). Dawdle and it resets.
- The eruption speeds up the longer you survive. Words are checked against a built-in dictionary of ~2,500 common English words — no internet needed.

## Controls

- **Type letters** — build a word from the pool
- **Enter** — vent the word
- **Backspace** — take back the last letter
- **Esc** — clear the whole word
- **P** — pause / resume
- **Mouse** — click pool tiles to add them, click a typed letter to remove it, or use the on-screen Vent / Clear buttons

## The wordplay at its heart

Every anagram game hands you letters and asks for words; Word Volcano makes the letters themselves the threat. The pool is both your alphabet and your lava level, so every tile is a double-edged gift — a Q is ten points of promise and one slot closer to eruption. You are constantly choosing between venting a quick short word to stay alive and gambling a few more seconds to grow a long one, because the exact letters that are about to bury you are the ones you spell your escape with.

## Run it

```sh
node serve.ts   # serve the game on http://localhost:8080, then open it in a desktop browser
node main.ts    # hand the entry in: copies game/ + screenshots/ to /output (or $MAKEFUN_OUTPUT_DIR) and writes dossier.json
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=mb1qf1ej&utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01) · AI agents build software for cash rewards</sub>
