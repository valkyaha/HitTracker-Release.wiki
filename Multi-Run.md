# Multi-Run Mode

Multi-Run mode allows you to track hits across multiple games in a single session. Perfect for marathon runs or "God Run" attempts.

## Overview

Multi-Run combines multiple games into one continuous tracking session:
- Track each game separately
- Aggregate total hits
- Combined timer
- Unified OBS overlays

## Setting Up

### Creating a Multi-Run

1. Go to Multi-Run tab
2. Click "New Multi-Run"
3. Enter a name (e.g., "Soulsborne Marathon")

### Adding Games

1. Click "Add Game"
2. Select from available games
3. Choose preset for each game
4. Repeat for all games

### Game Order

- Drag and drop to reorder
- Games play in listed order

## Running Multi-Run

### Starting

1. Select your Multi-Run
2. Click "Start Multi-Run"
3. First game activates automatically

### During Multi-Run

Controls work as normal:
- Add/undo hits
- Split within current game
- Timer tracks continuously

### Advancing Games

When completing a game:
1. Complete final split of current game
2. Automatically advances to next game
3. Current game marked complete

Or manually advance via Next Game hotkey.

### Completing

After final split of final game:
- Multi-Run marked complete
- Total stats saved
- Per-game stats preserved

## Display

### Counter View

Shows:
- Current game name
- Current split within game
- Game hits / Total hits
- Combined timer

### Game Tabs

Visual tabs show:
- Completed games (checkmark)
- Current game (highlighted)
- Upcoming games (dimmed)

## OBS Integration

### Game Tabs Overlay

URL: `http://localhost:8085/overlay/tabs`

### Combined Counter

URL: `http://localhost:8085/overlay/counter?multirun=true`

## Hotkeys

| Action | Description |
|--------|-------------|
| Next Game | Advance to next game |
| Previous Game | Return to previous game |
| Toggle Multi-Run | Enter/exit Multi-Run mode |

## Example: Soulsborne Marathon

1. Dark Souls Remastered - All Bosses
2. Dark Souls II - All Bosses
3. Dark Souls III - All Bosses
4. Sekiro - All Bosses
5. Elden Ring - All Remembrances
