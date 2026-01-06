# Autosplitter

The autosplitter automatically detects boss defeats by reading game memory.

## Supported Games

| Game | Algorithm | Status |
|------|-----------|--------|
| Dark Souls Remastered | Offset Table | Full Support |
| Dark Souls II SOTFS | Kill Counter | Full Support |
| Dark Souls III | Category Decomposition | Full Support |
| Sekiro | Category Decomposition | Full Support |
| Elden Ring | Binary Tree | Full Support |
| Armored Core VI | Binary Tree | Full Support |
| Bloodborne | Vision (Capture Card) | Via Plugin |
| Demon's Souls | Vision (Capture Card) | Via Plugin |

## How It Works

1. **Process Detection** - NYA Core finds the running game
2. **Pattern Scanning** - Locates memory structures
3. **Flag Reading** - Checks boss defeat flags
4. **Auto-Split** - Advances split when boss flag is set

## Using the Autosplitter

### Enable Autosplitter

1. Select a game with autosplitter support
2. Start the game
3. Go to Settings > Autosplitter
4. Click "Start Autosplitter"

### Status Indicators

| Status | Meaning |
|--------|---------|
| Searching... | Looking for game process |
| Attached | Connected to game |
| Running | Actively monitoring |
| Error | Connection failed |

### Manual Override

Hotkeys work alongside autosplitter:
- Manual splits take priority
- Reset works normally

## Configuration

### Global Settings

In Settings > Autosplitter:
- Enable/disable autosplitter
- Auto-start on game detection
- Scan interval (ms)

## Algorithms

### Category Decomposition (DS3, Sekiro)

Flags stored in categorized memory blocks:
```
Flag ID: 13000800
├── Category: 13 (div by 10,000,000)
├── Sub-category: 0 (div by 1,000)
└── Bit index: 800 (mod 1,000)
```

### Binary Tree (Elden Ring, AC6)

Flags stored in tree structure:
```
Flag ID: 10000800
├── Category: 1000 (flag / 10,000)
└── Bit: 800 (flag % 10,000)
```

### Offset Table (DS1 Remastered)

Direct offset lookup with flag decomposition.

### Kill Counter (DS2 SOTFS)

Tracks kill counts - boss dead if counter > 0.

## Vision-Based Autosplitter

For console games via capture card:

### Setup

1. Connect capture card
2. Install vision plugin
3. Configure capture source
4. Calibrate detection regions

### Supported Sources

- Capture cards (Elgato, AVerMedia)
- OBS virtual camera
- Window capture

## Troubleshooting

### Not Attaching

1. Verify game is running
2. Run NYA Core as administrator
3. Check anti-cheat interference

### Splits Not Triggering

1. Verify boss flag in plugin
2. Check for game version mismatch
3. Flag may already be set from previous playthrough

### False Positives

1. Contact plugin maintainer
2. Use manual override

## Performance

- CPU: Minimal (< 1%)
- Memory: ~10MB
- Scan rate: Configurable
