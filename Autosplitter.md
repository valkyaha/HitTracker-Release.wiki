# Autosplitter

The autosplitter automatically detects boss defeats and game events by reading game memory or analyzing screen capture.

## Supported Games

| Game | Algorithm | Platform | Status |
|------|-----------|----------|--------|
| Dark Souls Remastered | Offset Table | PC | Full Support |
| Dark Souls II SOTFS | Kill Counter | PC | Full Support |
| Dark Souls III | Category Decomposition | PC | Full Support |
| Sekiro: Shadows Die Twice | Category Decomposition | PC | Full Support |
| Elden Ring | Binary Tree | PC | Full Support |
| Armored Core VI | Binary Tree | PC | Full Support |
| Bloodborne | Vision | Console | Via Plugin |
| Demon's Souls | Vision | Console | Via Plugin |

## Memory-Based Autosplitter

### How It Works

1. **Process Detection** - NYA Core finds the running game process
2. **Pattern Scanning** - Locates memory structures using signatures
3. **Pointer Resolution** - Follows pointer chains to find flag data
4. **Flag Reading** - Checks boss defeat flags in memory
5. **Auto-Split** - Advances split when boss flag changes to defeated

### Enable Autosplitter

1. Select a game with autosplitter support
2. Start the game
3. Go to Settings > Autosplitter
4. Click "Enable Autosplitter"
5. Status will show "Attached" when connected

### Status Indicators

| Status | Meaning |
|--------|---------|
| Not Running | Autosplitter disabled |
| Searching... | Looking for game process |
| Attached | Connected to game, ready |
| Running | Actively monitoring flags |
| Error | Connection failed (see troubleshooting) |

### Configuration

In Settings > Autosplitter:

| Option | Description |
|--------|-------------|
| Enable Autosplitter | Master toggle |
| Auto-start on game detection | Start automatically when game launches |
| Behavior | Auto-split, Auto-advance, or Notify only |

### Behavior Modes

| Mode | Description |
|------|-------------|
| Auto-split | Automatically mark boss defeated and advance |
| Auto-advance | Only advance to next split (no defeat marking) |
| Notify only | Show notification, no automatic actions |

## Algorithms

Different games use different memory structures for boss flags:

### Category Decomposition (DS3, Sekiro)

Flags stored in categorized memory blocks:

```
Flag ID: 13000800
├── Category: 13 (flag / 10,000,000)
├── Sub-category: 0 ((flag / 1000) % 10000)
└── Bit index: 800 (flag % 1000)
```

Each category has a fixed-size block. Bit index determines which bit to check.

### Binary Tree (Elden Ring, AC6)

Flags stored in balanced tree structure:

```
Flag ID: 10000800
├── Category: 1000 (flag / 10,000)
└── Bit offset: 800 (flag % 10,000)
```

Tree is traversed to find category node, then bit is checked.

### Offset Table (DS1 Remastered)

Direct offset lookup with flag decomposition:

```
Flag ID: 11010100
├── Offset index: calculated from flag ranges
└── Bit position: within offset block
```

### Kill Counter (DS2 SOTFS)

Tracks kill counts rather than boolean flags:

```
Boss is dead if kill_count > 0
Supports Bonfire Ascetic (kill_count > ascetic_level)
```

## Custom Triggers

For advanced users, splits can have custom trigger configurations.

### Trigger Types

| Trigger Type | Description | Example Use |
|--------------|-------------|-------------|
| Event Flag | Standard boss defeat flag | Most bosses |
| Custom Flag | Any game flag by ID | Special events |
| IGT (In-Game Time) | Game timer value | Speedrun timing |
| Position | Player coordinates | Area transitions |
| Map Area | Current map/zone ID | Zone-based splits |
| Loading | Loading screen state | Load removal |
| Blackscreen | Fade to black detection | Cutscene detection |
| Attributes | Character stats | Build milestones |
| NG+ Level | New Game Plus cycle | NG+ runs |
| Player Health | Current HP value | Death detection |
| Player Loaded | Character fully loaded | Game start |
| Screen State | Menu/gameplay state | Menu detection |
| Boss Kill Count | Multi-kill tracking | DS2 Ascetics |
| Warp | Bonfire warp event | Travel detection |
| Credits | Credits rolling | Run completion |

### Trigger Configuration

1. Go to Games > Select game > Edit split
2. Enable "Custom Triggers"
3. Click "Add Trigger"
4. Select trigger type and configure:

| Option | Description |
|--------|-------------|
| Trigger Type | Type of condition |
| Comparison | ==, !=, >, >=, <, <= |
| Value | Target value to compare |
| Logic | AND/OR with other triggers |

### Trigger Logic

Combine multiple triggers:

| Logic | Description |
|-------|-------------|
| AND | All triggers must be true |
| OR | Any trigger can be true |

Example: Boss defeated AND player health > 0 (survived the fight)

### Kill Count Triggers

For bosses that can be fought multiple times (Dark Souls 2 with Bonfire Ascetics):

1. Edit split
2. Set "Kill Count Target" to desired value
3. Autosplitter tracks boss defeats and triggers on target

## Vision-Based Autosplitter

For console games played via capture card.

### How It Works

1. **Video Capture** - Capture frames from game window/capture card
2. **Frame Analysis** - Process frames for visual patterns
3. **Pattern Matching** - Compare against known boss defeat sequences
4. **Event Detection** - Trigger splits on pattern match

### Setup

1. Connect capture card or configure window capture
2. Install vision plugin for your game
3. Go to Settings > Vision Autosplitter
4. Select capture source (window or device)
5. Select vision plugin
6. Start vision detection

### Capture Sources

| Source | Description |
|--------|-------------|
| Capture Card | Elgato, AVerMedia, etc. |
| Window Capture | OBS preview, emulator window |
| Screen Region | Specific screen area |

### Detection Types

| Type | Description |
|------|-------------|
| Template Matching | Compare frame regions to reference images |
| OCR | Read text (boss names, "Victory") |
| Color Detection | Detect specific color patterns |
| Motion Detection | Detect screen transitions |

### Creating Vision Plugins

1. Go to Vision Autosplitter > Create Plugin
2. Name your plugin
3. Add detection templates:
   - Capture reference frames
   - Define detection regions
   - Set confidence thresholds
4. Test with captured footage
5. Export plugin

### Test Mode

Test vision triggers without affecting your run:

1. Enable Test Mode in Vision settings
2. Play game or video footage
3. View detection events in real-time
4. Adjust thresholds as needed

## Plugin Memory Settings

### Viewing Plugin Settings

1. Go to Games > Select plugin game
2. Click gear icon (plugin settings)
3. Go to "Memory Settings" tab

### Customizing Memory

For advanced users - modify autosplitter addresses:

| Setting | Description |
|---------|-------------|
| Process Names | Executable names to detect |
| Base Address | Starting memory address (hex) |
| Pointer Chain | Offset chain to data (hex, comma-separated) |
| Pattern | Signature for pattern scanning |

### Boss Flags

View and edit boss flag IDs:

| Field | Description |
|-------|-------------|
| Boss ID | Internal identifier |
| Boss Name | Display name |
| Flag ID | Memory flag value |
| DLC | Whether boss is from DLC |

## Troubleshooting

### Not Attaching to Game

1. **Game not running** - Start the game first
2. **Admin rights** - Run NYA Core as Administrator
3. **Anti-cheat** - Some anti-cheat blocks memory access
4. **Wrong version** - Game may have updated, plugin needs update
5. **Platform** - Check plugin supports your platform (Steam, GOG, etc.)

### Splits Not Triggering

1. **Verify boss flag** - Check plugin has correct flag ID
2. **Game version** - Memory addresses may have changed
3. **Already defeated** - Flag may be set from previous playthrough
4. **New save** - Start fresh save if flags are already set
5. **Manual override** - Use hotkey to split manually

### False Positives

1. **Plugin bug** - Report to plugin maintainer
2. **Use manual mode** - Switch to notify-only behavior
3. **Disable autosplitter** - Use manual splitting

### Vision Not Detecting

1. **Capture source** - Verify correct window/device selected
2. **Resolution** - Match capture resolution to reference
3. **Threshold** - Lower confidence threshold
4. **Lighting** - In-game brightness affects detection
5. **Framerate** - Ensure adequate capture framerate

## Performance

Autosplitter is designed for minimal impact:

| Metric | Value |
|--------|-------|
| CPU Usage | < 1% |
| Memory | ~10MB |
| Scan Rate | 60Hz (configurable) |
| Latency | < 16ms |

### Optimization

- Increase scan interval for lower CPU usage
- Vision autosplitter uses more resources than memory-based
- Close unnecessary background applications

## Linux/Proton Support

Memory autosplitter works with Proton/Wine games:

1. Game must be running in Proton/Wine
2. NYA Core needs permissions to access Wine process
3. Process name may differ (e.g., `DarkSoulsIII.exe` via Wine)
4. Some games may require additional configuration

### Known Limitations

- Not all games work via Proton
- Some anti-cheat incompatible with Proton memory access
- Vision autosplitter recommended for problematic games
