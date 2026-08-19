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
- Optional "double out" rule (bust on a score that would leave 0 or 1 remaining, unless double out is off)
- Quick-score buttons for common throws (26, 45, 60, 100, 180, etc.) plus a full numeric keypad
- Per-player running average and turn count
- Turn history log for the game in progress
- Match history — every completed game is saved (date, mode, winner, per-player stats), viewable from the "History" link in the header
- Undo last turn
- Game state and match history are saved to the browser's local storage, so a page refresh won't lose your game or past results
