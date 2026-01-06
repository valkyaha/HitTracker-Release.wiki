# Hit Tracking

## Core Concepts

### Hits
A "hit" represents damage taken during a run. The goal is typically to minimize hits or achieve a "no-hit" run.

### Splits
Splits divide your run into sections, usually one per boss. Each split tracks:
- Current hits for this attempt
- Personal best (PB) hits
- Best ever (gold) hits

### Personal Best (PB)
Your best completed run. When you finish a run with fewer total hits than your PB, it becomes the new PB.

### Gold Splits
The best segment for each split across all attempts, regardless of whether the run was completed.

## Counter View

### Main Display

- **Current Split Name** - Which boss/section you're on
- **Split Hits** - Hits taken on current split
- **Total Hits** - Cumulative hits for the run
- **Timer** - Elapsed time (optional)
- **PB Delta** - How you compare to your PB (+3 behind, -2 ahead)

### Default Controls

| Action | Default Hotkey |
|--------|---------------|
| Add Hit | Numpad + |
| Undo Hit | Numpad - |
| Split | Numpad Enter |
| Previous Split | Numpad * |
| Reset | Numpad 0 |

## Games and Presets

### Selecting a Game

1. Go to Games tab
2. Browse available games
3. Click to select

### Presets

Pre-configured split lists for common categories:
- **Any%** - Minimum required bosses
- **All Bosses** - All main game bosses
- **All Bosses + DLC** - Including DLC content

### Custom Games

1. Go to Games > Custom
2. Click "New Game"
3. Enter game name
4. Add splits manually

## Split Management

### Adding Splits

1. Go to Splits tab
2. Click "Add Split"
3. Enter split name
4. Optionally add image

### Editing Splits

- **Rename** - Click split name to edit
- **Reorder** - Drag and drop
- **Delete** - Click X button

### Split Images

Supported formats: PNG, JPG, GIF, WebP

## Practice Mode

For practicing without affecting stats:
- Toggle via button or hotkey
- Hits don't save to PB
- Golds don't update
- Visual indicator shown

## Run Lifecycle

### Starting a Run

A run starts when you:
- Add your first hit
- Complete first split
- Start the timer

### Completing a Run

After final split:
- Run marked complete
- If better than PB, new PB saved
- Gold splits updated

### Resetting

Reset clears current progress:
- Hits reset to 0
- Timer resets
- Returns to first split

## Timer

### Timer Modes

- **Auto** - Starts on first action
- **Manual** - Start/pause manually
- **External** - Use with LiveSplit

### Timer Controls

| Action | Hotkey |
|--------|--------|
| Start/Resume | F1 |
| Pause | F2 |
| Reset | F3 |
