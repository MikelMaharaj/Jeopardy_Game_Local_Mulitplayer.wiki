# User Guide

## Starting a Game
1. Launch the application.
2. Click **Start Game** (or **Load Board**) to select a question file (JSON/XML/CSV).
3. Enter the number of players (1–4).
4. Enter each player’s name.

## Playing
- Current player is shown at the top.
- Click on a **category/value** cell to select a question.
- A dialog shows:
  - Question text
  - Options A–D
- Select an option and submit.

Scoring:
- Correct answer → score **+ question value**
- Incorrect answer → score **– question value**
- Turn passes to the next player.

Used clues:
- Once a clue is played, its cell is disabled/blank to prevent reuse.

## Ending a Game
- When all clues are used, no more questions can be selected.
- Click **Generate Report** to save the text summary.
- `game_event_log.csv` is updated throughout the session.
