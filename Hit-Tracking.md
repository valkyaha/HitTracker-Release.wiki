# Hit Tracking

## Core Concepts

### Hits
A "hit" represents damage taken during a run. The goal is typically to minimize hits or achieve a "no-hit" run.

### Splits
Splits divide your run into sections, usually one per boss. Each split tracks:
- Current hits for this attempt
- Personal best (PB) hits
- Best ever (gold) hits
- Average hits across attempts

### Personal Best (PB)
Your best completed run. When you finish a run with fewer total hits than your PB, it becomes the new PB.

### Gold Splits
The best segment for each split across all attempts, regardless of whether the run was completed.

## Counter View

### Main Display

- **Current Split Name** - Which boss/section you're on
- **Split Hits** - Hits taken on current split
- **Total Hits** - Cumulative hits for the run
- **Timer** - Elapsed time with pause/resume
- **PB Delta** - How you compare to your PB (+3 behind, -2 ahead)
- **Attempt Counter** - Current attempt number (persists across restarts)

### Comparison Methods

| Method | Description |
|--------|-------------|
| Personal Best | Compare against your best completed run |
| Best Segments | Compare against best split from any attempt |
| Average Segments | Compare against your average per split |
| Latest Run | Compare against your most recent run |
| Sum of Best | Theoretical best (sum of all golds) |

### Default Controls

| Action | Default Hotkey |
|--------|---------------|
| Add Hit | Numpad + |
| Undo Hit | Numpad - |
| Boss Defeated (Split) | Numpad Enter |
| Previous Split | Numpad / |
| Reset Run | Numpad * |
| Start/Pause Timer | Numpad 1 |

## Games and Presets

### Selecting a Game

1. Go to Games tab
2. Browse available games (plugins auto-download)
3. Click to select game
4. Choose a preset (Any%, All Bosses, etc.)

### Presets

Pre-configured split lists for common categories:
- **Any%** - Minimum required bosses
- **All Bosses** - All main game bosses
- **All Bosses + DLC** - Including DLC content
- **All Remembrances** - Elden Ring specific

### Custom Games

1. Go to Games > Custom Games section
2. Click "+ New Game"
3. Enter game name and short name
4. Add splits manually or paste from list

## Split Management

### Adding Splits

1. Select a game/preset
2. Click "+ Add Split" or use the split editor
3. Enter split name
4. Optionally add image and configure options

### Split Options

| Option | Description |
|--------|-------------|
| Name | Display name for the split |
| Image | Optional icon/image for the split |
| Boss ID | Link to autosplitter boss flag |
| Completion Mode | Hits-only, Timer-only, or Both |
| Target Time | Optional pacing target (mm:ss) |
| Kill Count | For multi-kill bosses (DS2 ascetics) |

### Editing Splits

- **Rename** - Click split name to edit inline
- **Reorder** - Drag and drop to new position
- **Delete** - Click trash icon
- **Edit Details** - Click edit icon for full options

### Split Images

Supported formats: PNG, JPG, GIF, WebP

Images display in:
- Counter view (current split)
- Splits list overlay
- OBS overlays

## Practice Mode

Practice without affecting your main statistics. Perfect for learning boss patterns or specific sections.

### Enabling Practice Mode

- Click the "Practice" toggle button in the counter view
- Or use the Practice Mode hotkey (configurable)
- Visual indicator shows "PRACTICE MODE" when active

### Practice Mode Features

| Feature | Description |
|---------|-------------|
| Separate Stats | Practice statistics tracked separately from main stats |
| No PB Updates | Your personal best is never affected |
| No Gold Updates | Gold splits remain unchanged |
| Save State Sync | Backup and restore game saves per split |
| Visual Indicator | Clear "PRACTICE MODE" label displayed |

### Save State Management

Practice mode includes a powerful save state organizer that lets you backup and restore game saves for each split.

#### Setting Up Save Location

1. Go to Games > Select your game
2. Click the plugin settings (gear icon)
3. Go to "Save Location" tab
4. Configure the save file/folder path:
   - Windows: `%APPDATA%/DarkSoulsIII/...`
   - Linux: `~/.local/share/...`
5. Select save type: Single File or Folder

#### Using Save States

| Action | How | Description |
|--------|-----|-------------|
| Save | Hotkey or button | Backup current save for current split |
| Load | Hotkey or button | Restore save for current split |
| View Backups | Plugin settings | See all backups for current preset |

#### Save Organizer per Split

Each split maintains its own backup storage:

```
NYA Core Data/
└── practice_saves/
    └── dark_souls_3/
        └── all_bosses/
            ├── iudex_gundyr/
            │   └── backup_2024-01-15_14-30-00/
            ├── vordt/
            │   └── backup_2024-01-15_15-45-00/
            └── ...
```

#### Save State Workflow

1. **Setup**: Configure save location in plugin settings
2. **Practice**: Enable practice mode, navigate to desired split
3. **Save**: Press Save hotkey to backup current game save
4. **Attempt**: Practice the boss/section
5. **Load**: Press Load hotkey to restore and retry
6. **Repeat**: Iterate until satisfied

### Practice Statistics

View practice-specific stats in Statistics > Practice Stats:
- Games practiced
- Splits practiced
- Hits per split (practice only)
- Hardest practice splits
- Clear practice stats separately

## Run Lifecycle

### Starting a Run

A run starts when you:
- Add your first hit
- Complete first split (boss defeated)
- Start the timer manually

The attempt counter increments when a new run begins.

### During a Run

- Track hits with Add Hit hotkey
- Undo accidental hits immediately
- Advance splits when bosses are defeated
- Timer tracks automatically (if enabled)
- Delta shows comparison to selected method

### Completing a Run

After defeating the final boss:
1. Run marked as complete
2. Statistics updated (attempts, completions)
3. If better than PB → New PB saved
4. Gold splits updated for any improved segments
5. Completion rate recalculated

### Resetting

Reset clears current progress:
- Hits reset to 0
- Timer resets to 0
- Returns to first split
- Attempt counter increments (for no-hit mode)
- Statistics record the reset location

## Timer

### Timer Modes

| Mode | Description |
|------|-------------|
| Real Time (RT) | Wall clock time including loads |
| Game Time (GT) | Excludes load times (requires autosplitter) |

### Timer Controls

| Action | Description |
|--------|-------------|
| Start | Begin timing |
| Pause | Pause without reset |
| Resume | Continue from paused time |
| Reset | Clear timer to 0 |

### Timer Settings

- **Auto-start** - Timer starts on first hit/split
- **Auto-stop on last split** - Stop when run completes
- **Default timing method** - RT or GT preference

## Split Completion Modes

Configure how splits are marked complete:

| Mode | Description |
|------|-------------|
| Hits Only | Split completes on manual input only |
| Timer Only | Split completes when target time reached |
| Both | Requires both conditions to complete |

### Target Times

Set optional target times per split for pacing:

1. Edit split details
2. Set target time (mm:ss format)
3. Timer mode will complete split when reached

## Advanced Features

### Split Colors

Splits display with color coding:
- **Gold** - New best segment (personal record)
- **Green** - Ahead of comparison
- **Red** - Behind comparison
- **White** - On pace

### Possible Time Save

Shows potential improvement for each split:
- Calculated as: Current Average - Gold
- Helps identify where to focus practice

### Segment Time Tracking

Each split tracks:
- Current segment time
- Best segment time (gold)
- Average segment time
- PB segment time
