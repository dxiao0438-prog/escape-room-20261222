# The Night Post Office — 夜班邮局密室

[![make.fun bounty](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/dxiao0438-prog/escape-room-20261222/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/dxiao0438-prog/escape-room-20261222/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)

The night clerk locked you inside a moonlit post office and left. One room, seen
in a single frame — wooden counter, stopped clock, red mailbox, parcel shelves,
iron safe, and a back door with **three locks**. Every clue hides in plain
sight; nothing is pixel-hunting.

## How to play

Open `game/index.html` in a desktop browser (fully offline, one file, no
network). Click any object to inspect it up close; hover shows its name. The
inventory bar at the bottom always shows what you carry. Timer and move count
run in the top bar; escaping shows your time and a grade (S/A/B/C).

## The three locks (a chain)

1. **Code drawer** — the wall clock stopped at **11:47** and the last-post
   poster reads *Night Route 11, Box 47* (the mailbox plate repeats `11 · 47`).
   Four digits: `1147`. Type them on your keyboard or tap the on-screen keypad.
   Inside: a sealed letter (and the magnifier on the counter reads the fine
   print).
2. **Safe dial** — the letter says to sort the safe like the parcels:
   *small first, large second, fragile last* — **7 → 19 → 4**. Turn the dial
   with ←/→ arrow keys or the −1/+1 buttons, press **SET** at each number.
   A wrong stop spins the dial back to zero. Inside: the brass key.
3. **Back door** — turn the brass key and walk out into the moonlight.

Wrong codes shake and buzz; unlocks chime (WebAudio-synthesised, no audio
files). `Esc` closes any close-up.

## Screenshots

`?shot=1..4` on the game URL jumps to deterministic states used for the
screenshots: cover panorama, drawer keypad close-up, safe dial close-up, and
the victory screen. See `shots.json`.
