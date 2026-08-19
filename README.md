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
- Optional "double out" rule (bust on a score that would leave 0 or 1 remaining, unless double out is off)
- Checkout suggestions — shows a possible finishing route (e.g. "T20 T20 Bull") whenever a player's remaining score is a valid checkout (2-170)
- Quick-score buttons for common throws (26, 45, 60, 100, 180, etc.) plus a full numeric keypad
- Confetti + a "180!" pop-up whenever someone scores a maximum 180
- Confetti + trophy screen when a player wins the match, with per-player legs/average/180 count
- Per-player running average, legs won, and 180 count
- Turn history log for the leg in progress
- Match history — every completed match is saved (date, mode, winner, per-player stats), viewable from the "History" link in the header
- Undo last turn
- Game state and match history are saved to the browser's local storage, so a page refresh won't lose your game or past results
