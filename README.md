# Darts Tracker

A simple, mobile-friendly 501/301 darts score tracker. Single HTML file, no build step, no dependencies.

## Running it

Just open `index.html` in a browser, or serve the folder locally:

```
python3 -m http.server 8000
```

Then visit `http://localhost:8000` (or on your phone, `http://<your-computer-ip>:8000`).

On a phone you can also "Add to Home Screen" for a more app-like feel.

## Features

- 501 or 301 games, 2-8 players
- Match length: single leg, best of 3, or best of 5 (leg starter alternates each leg)
- Dart-by-dart scoring — pick a multiplier (Single/Double/Triple), then tap the number (or 25 / Bull / Miss) for each of up to 3 darts per turn, so the tracker knows exactly what was thrown
- Optional "double out" rule, correctly enforced per-dart: reaching exactly 0 on a Single or Triple (instead of a Double or Bullseye) busts the turn, just like real double-out darts — the tracker isn't just checking the arithmetic, it checks which ring the finishing dart actually landed in
- Checkout suggestions — shows a possible finishing route (e.g. "T20 T20 Bull") whenever a player's remaining score is a valid checkout (2-170)
- Confetti + a "180!" pop-up whenever someone scores a maximum 180
- Confetti + trophy screen when a player wins the match, with per-player legs/average/180 count
- Per-player running average, legs won, and 180 count
- Turn history log for the leg in progress
- Match history — every completed match is saved (date, mode, winner, per-player stats), viewable from the "History" link in the header
- Undo last turn
- Game state and match history are saved to the browser's local storage, so a page refresh won't lose your game or past results
