# Multi-Run Mode

Multi-Run mode allows you to track hits across multiple games in a single session. Perfect for marathon runs, "God Run" attempts, or Soulsborne challenge runs.

## Overview

Multi-Run combines multiple games into one continuous tracking session:

- **Chained Games** - Play multiple games in sequence
- **Combined Statistics** - Aggregate hit totals across all games
- **Per-Game Tracking** - Individual statistics per game
- **Unified Timer** - Single timer for entire multi-run
- **Preset System** - Save and load favorite combinations
- **OBS Integration** - Game tabs overlay shows progress

## Setting Up Multi-Run

### Creating a Multi-Run Session

1. Go to the Multi-Run tab in the sidebar
2. You'll see the game queue (initially empty)
3. Use the dropdowns to add games

### Adding Games

1. Select a game from the first dropdown
2. Select a preset from the second dropdown
3. Click "Add Game"
4. Repeat for all games in your run

### Game Order

Games play in the order listed:
- Drag and drop to reorder
- First game starts when you begin
- Each game transitions to the next on completion

### Removing Games

- Click the X button on any game to remove it
- Click "Clear All" to empty the entire queue

## Multi-Run Presets

Save your favorite game combinations for quick loading.

### Saving a Preset

1. Add all games to your session
2. Click "Save as Preset"
3. Enter a name (e.g., "Soulsborne Marathon")
4. Optionally add a description
5. Click Save

### Loading a Preset

1. Go to "Saved Presets" section
2. Click on a preset to load it
3. Games are added to your queue
4. Edit if needed before starting

### Managing Presets

| Action | How |
|--------|-----|
| Edit | Click edit icon on preset |
| Delete | Click delete icon on preset |
| Duplicate | Load, modify, save as new |

### Remote Presets

Official multi-run presets available:
- Soulsborne Trilogy
- Dark Souls Trilogy
- Complete Soulsborne
- Custom community presets

Download from the Presets browser.

## Running a Multi-Run

### Starting

1. Ensure games are in your queue
2. Click "Start Multi-Run"
3. First game becomes active
4. Timer starts on first action

### During Multi-Run

All standard controls work:
- Add/undo hits
- Split within current game
- Timer runs continuously
- View combined totals

### Game Status

Each game shows its status:

| Status | Meaning |
|--------|---------|
| Pending | Not yet started |
| Active | Currently playing |
| Completed | Finished successfully |
| Hit | Completed with hits |

### Advancing Between Games

When you complete the final split of a game:

1. Game is marked complete
2. Next game automatically loads
3. Split resets to first boss
4. Hits continue to accumulate

Or manually advance:
- Use the "Next Game" button
- Or configure a hotkey

### Going Back

If you need to revisit a previous game:
- Use the "Previous Game" button
- Or click on the game in the list
- Be careful - this affects your run continuity

### Completing Multi-Run

After final split of final game:
1. Multi-Run marked complete
2. Total statistics saved
3. Per-game stats preserved
4. Celebration!

## Multi-Run Display

### Counter View

Shows enhanced information:
- Current game name and icon
- Current split within game
- Game progress (e.g., "Game 3/5")
- Split hits / Game hits / Total hits
- Combined timer

### Game Progress

Visual progress through games:
- Completed games: Checkmark
- Current game: Highlighted
- Upcoming games: Dimmed
- Hit games: Special indicator

### Session Stats

Real-time session statistics:
- Total hits across all games
- Games completed
- Current game hits
- Total time elapsed

## Multi-Run Settings

### Per-Game Settings

Each game in multi-run uses:
- Its own preset configuration
- Its own split list
- Its own PB comparison (optional)

### Status Images

Customize status display per game:

1. Go to Multi-Run settings
2. Configure status images:
   - Idle image
   - Active image
   - Completed image
   - Hit image

### Transition Behavior

Configure what happens between games:
- Auto-advance to next game
- Pause for confirmation
- Show transition screen

## OBS Integration

### Game Tabs Overlay

Shows all games with status:

URL: `http://localhost:9876/game_tabs`

Features:
- Game icons/images
- Status badges
- Current game highlight
- Compact or expanded view

### Customization

Style game tabs overlay:
- Badge size and layout
- Status colors
- Border styles
- Background transparency
- Game images toggle

### Combined Counter

Counter shows multi-run totals:

Add `?multirun=true` to counter URL for multi-run specific display.

## Statistics

### Multi-Run Specific Stats

Tracked separately from single-game runs:

| Statistic | Description |
|-----------|-------------|
| Multi-Runs Started | Total attempts |
| Multi-Runs Completed | Successful completions |
| Best Total Hits | Lowest combined hits |
| Best Total Time | Fastest completion |
| Per-Game Breakdown | Stats per game in preset |

### Preset Statistics

Each saved preset tracks:
- Attempts using this preset
- Completions
- Best performance
- Average performance

### Viewing Stats

1. Go to Statistics
2. Select "Multi-Run" section
3. View overall or per-preset stats

## Example Multi-Runs

### Soulsborne Marathon

Classic 5-game challenge:
1. Dark Souls Remastered - All Bosses
2. Dark Souls II SOTFS - All Bosses
3. Dark Souls III - All Bosses
4. Sekiro - All Bosses
5. Elden Ring - All Remembrances

### Dark Souls Trilogy

The original trilogy:
1. Dark Souls Remastered - Any%
2. Dark Souls II SOTFS - Any%
3. Dark Souls III - Any%

### FromSoft Complete

Everything FromSoft:
1. Demon's Souls
2. Dark Souls Remastered
3. Dark Souls II
4. Bloodborne
5. Dark Souls III
6. Sekiro
7. Elden Ring
8. Armored Core VI

## Tips for Multi-Runs

### Preparation

1. **Practice each game** - Know your routes
2. **Test the preset** - Run through once
3. **Check autosplitter** - Ensure all games work
4. **Prepare physically** - Long sessions need breaks

### During the Run

1. **Stay focused** - Don't rush between games
2. **Take breaks** - Scheduled pauses help
3. **Stay hydrated** - Long sessions need water
4. **Track progress** - Know where you are

### Recovery from Mistakes

- Use Previous Game if needed
- Manual splits override autosplitter
- Reset individual games if necessary
- Don't give up on bad starts

## Hotkeys

| Action | Description |
|--------|-------------|
| Next Game | Advance to next game |
| Previous Game | Return to previous game |
| Standard Hotkeys | All normal controls work |

Configure in Settings > Hotkeys.

## Troubleshooting

### Game Not Loading

1. Verify game plugin is installed
2. Check preset exists
3. Restart multi-run

### Wrong Game Active

1. Use Previous/Next Game buttons
2. Click directly on correct game
3. Check game order in queue

### Stats Not Saving

1. Complete the multi-run fully
2. Check for errors in settings
3. Verify storage permissions
