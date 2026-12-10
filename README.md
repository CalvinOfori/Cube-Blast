# Cube Burst

A block-puzzle game for the browser, inspired by games like Block Blast. You drag pieces onto an 8×8 board and fill rows or columns to clear them. The game ends when none of your pieces fit.

The whole game is a single self-contained HTML file. It needs no build step, no libraries and no asset files. Sound effects and background music are generated in code with the Web Audio API.

---

## Features

- **Touch and mouse controls.** While you drag, the piece floats above your finger, a ghost preview shows where it will land, and lines that are about to clear light up.
- **Three game modes:** Classic (endless), Daily challenge and Adventure (10 levels).
- **Combos and streaks.** You score more for clearing several lines at once and for clearing on moves in a row.
- **Undo.** You get one per game and can earn up to three.
- **Adaptive dealing.** The game deals kinder pieces when the board is crowded and tougher ones when it's empty.
- **Game feel.** Blocks squash when they land, cleared blocks burst into particles, the screen shakes on big combos, and phones vibrate where supported.
- **Sound effects and background music.** Both are generated live, and each theme has its own music loop that builds while you're on a streak.
- **Five block themes:** Classic, Candy, Wood, Neon and Kente. The last four unlock as you clear lines.
- **Stats.** The game tracks games played, average score, best scores, most lines cleared in one move, longest streak and total lines.
- **Auto-save.** The game saves after every move and picks up where you left off.

---

## How to play

1. You get three pieces at a time in the tray below the board.
2. Drag a piece onto the board. Pieces can't be rotated.
3. Fill a whole row or column and it clears. Several can clear at once.
4. When all three pieces are placed, you get three new ones.
5. The game ends when none of the pieces left in your tray fit anywhere. Pieces that can't fit are greyed out.

### Scoring

| Action | Points |
|---|---|
| Placing a piece | 1 point per block |
| Clearing lines | 10 × (lines cleared)² × streak |
| Clearing the whole board | +300 bonus |

- **Combo:** clearing 2 lines in one move scores 4× the base, and clearing 3 scores 9×.
- **Streak:** the streak goes up by one each time a move clears at least one line. It resets to zero after 3 moves in a row that don't clear anything.

### Undo

- Every game starts with **1 undo**.
- You earn **+1 undo** for clearing 3 or more lines at once, or for clearing the whole board. You can hold up to 3.
- Undo takes back your last move. It also works from the game-over screen.

---

## Game modes

### Classic
Endless play with adaptive dealing. Your best score is saved.

### Daily challenge
Everyone who plays on the same day gets the same sequence of pieces, because the sequence is generated from the date. That makes daily scores directly comparable. Adaptive dealing is turned off in this mode to keep it fair. The game records your best score for each day.

### Adventure
Ten levels, each with a goal. Some boards start with blocks already placed. Gems sit on some of those blocks, and you collect a gem by clearing the row or column it's in. Finishing a level unlocks the next one.

| Level | Goal | Move limit |
|---|---|---|
| 1 | Collect 3 gems | None |
| 2 | Score 800 | 20 |
| 3 | Collect 5 gems | None |
| 4 | Clear 10 lines | 25 |
| 5 | Collect 6 gems | 30 |
| 6 | Score 1,500 | 25 |
| 7 | Collect 8 gems | 35 |
| 8 | Clear 16 lines | 30 |
| 9 | Collect 10 gems | 40 |
| 10 | Score 3,000 | 35 |

---

## Themes

You unlock themes by clearing lines, counted across all your games.

| Theme | Unlocks at | Music |
|---|---|---|
| Classic | Available from the start | Bright, mid-tempo |
| Candy | 50 lines | Bouncy and upbeat |
| Wood | 150 lines | Slow, marimba-style |
| Neon | 300 lines | Fast synth, minor key |
| Kente | 500 lines | Highlife-flavoured bass line |

Change the theme from the menu (☰).

---

## Controls

| Button | What it does |
|---|---|
| ☰ Menu | Game modes, adventure levels, themes and stats |
| Undo | Takes back the last move. The badge shows how many undos you have left |
| Music note | Turns the background music on or off |
| Speaker | Turns the sound effects on or off |

Music starts on your first tap, because browsers block sound until the player interacts with the page. All sound pauses when you switch to another tab or app.

---

## Running it

The game is one file, `cube-burst.html`.

- **Simplest:** open the file in any modern browser.
- **Local server (optional):**
  ```bash
  python3 -m http.server 8000
  # then visit http://localhost:8000/cube-burst.html
  ```
- **Hosting:** upload the file to any static host, such as GitHub Pages, Netlify or Vercel. Rename it to `index.html` if you want it to load at the root URL.

---

## How it works

| Part | Approach |
|---|---|
| Board | An array of 64 numbers: 0 means empty, 1–8 is a colour in the current theme's palette |
| Pieces | 14 base shapes, expanded into every rotation and mirror image, and picked by weighted random choice |
| Clearing | After each placement, every full row and column is found first, then all of them are cleared at once |
| Adaptive dealing | The game generates 14 candidate sets of three pieces and scores each one against how full the board is. Above 50% full it usually favours pieces that fit and can clear a line. Below 25% full it favours bigger pieces |
| Daily seed | A seeded random generator (mulberry32) keyed on the local date (`YYYYMMDD`) |
| Rendering | DOM grid cells styled with CSS, plus a `<canvas>` layer for particles |
| Input | Pointer events, so one code path handles both touch and mouse |
| Audio | Web Audio API: oscillators for notes, a noise buffer for hi-hats, and a timed scheduler that plans notes slightly ahead for the music |
| Storage | `localStorage` (see below) |

### Saved data

| Key | Contents |
|---|---|
| `cb-meta` | Settings (theme, sound, music), stats, daily best scores, adventure progress |
| `cb-save-classic` | The Classic game in progress |
| `cb-save-daily` | Today's daily game in progress |
| `cb-save-adventure` | The Adventure level in progress |

Clearing your browser's site data resets everything.

---

## Roadmap ideas

- Install as an app on the home screen: add a web manifest and a service worker, then host the game on its own site
- Publish on the Play Store by wrapping the game with Capacitor, or port it to Godot
- An online leaderboard for the daily challenge
- More adventure levels and new goal types, such as ice blocks or locked cells
- Haptics and sound tuned for each theme

---

## License

Add your preferred license here (for example, MIT).
