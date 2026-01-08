# Features Overview

NYA Core is a professional hit counter and run tracker designed for challenge runs and speedrunning in Souls-like games.

## Core Features

### Hit Counter
- Real-time hit tracking with customizable hotkeys
- Per-split and total hit counts
- Personal best (PB) tracking and comparison
- Gold split records (best segment ever)
- Delta comparison (ahead/behind PB)
- Undo functionality for accidental hits
- Attempt counter that persists across restarts

### Split System
- Unlimited splits per run
- Custom split names and images
- Drag-and-drop reordering
- Split completion modes: Hits-only, Timer-only, or Both
- Target time per split for pacing
- Multi-kill tracking (for ascetic runs in DS2)

### Timer
- Built-in run timer with millisecond precision
- Start, pause, resume, and reset controls
- Real Time (RT) and Game Time (GT) modes
- Auto-stop on final split completion
- Syncs with splits and PB comparison

### Personal Bests
- Automatic PB detection on run completion
- Per-split PB hit tracking
- Gold splits (best ever segment across all attempts)
- Multiple comparison methods:
  - Personal Best
  - Best Segments
  - Average Segments
  - Latest Run
  - Sum of Best

## Game Support

### Built-in Games
- Pre-configured boss lists from plugins
- Speedrun presets (Any%, All Bosses, All Bosses + DLC)
- Auto-download and update from online repository
- Support for: Dark Souls 1/R, DS2, DS3, Sekiro, Elden Ring, AC6

### Custom Games
- Create your own games without plugins
- Define custom splits with names and images
- Save as reusable presets
- Full control over split configuration

### Autosplitter
- **Memory-based** - Automatic boss detection via memory reading
  - Supported: DS1R, DS2, DS3, Sekiro, Elden Ring, AC6
  - Multiple algorithms: Category Decomposition, Binary Tree, Offset Table, Kill Counter
- **Vision-based** - Screen capture detection for console games
  - Works with capture cards (Elgato, AVerMedia)
  - OCR and template matching
  - Custom vision plugins

## Practice Mode

Practice without affecting your main statistics:

- **Toggle On/Off** - Instant switch via button or hotkey
- **Separate Statistics** - Practice stats tracked separately
- **Save State Management** - Backup game saves per split
- **Save Organizer per Split** - Each split has dedicated backup storage
- **Quick Save/Load** - Hotkey support for rapid practice
- **Visual Indicator** - Clear "PRACTICE MODE" display
- **Platform Support** - Windows and Linux save paths

### Save State Sync

1. Configure game save location in plugin settings
2. Use Save hotkey to backup current save at current split
3. Use Load hotkey to restore save for current split
4. Each split maintains its own backup history

## Multi-Run Mode

Track multiple games in a single session for marathon or "God Run" attempts:

- **Game Queue** - Add multiple games in sequence
- **Combined Tracking** - Aggregate hit totals across all games
- **Per-Game Stats** - Individual statistics per game
- **Unified Timer** - Single timer for entire multi-run
- **Game Tabs Overlay** - Visual progress through games
- **Automatic Transitions** - Auto-advance to next game on completion
- **Multi-Run Presets** - Save and load custom game combinations
- **Status Images** - Custom images per game state (idle, active, completed)

## OBS Integration

### Overlays
- **Hit Counter** - Main counter display with timer
- **Splits List** - Boss checklist with progress and hits
- **Progress Bar** - Visual progress indicator
- **Game Tabs** - Multi-run game selector with status badges
- **Composite Layouts** - Combine multiple overlays

### Customization
- Theme presets with one-click application
- Full CSS customization support
- Custom background images
- Font family, size, and color control
- Transparency and opacity settings
- Border radius and styling
- Real-time preview in app
- Save/load style presets
- Responsive scaling with drag-resize

### Overlay URLs
All overlays accessible via browser source:
- Counter: `http://localhost:9876/hit_counter`
- Splits: `http://localhost:9876/splits`
- Progress: `http://localhost:9876/progress`
- Game Tabs: `http://localhost:9876/game_tabs`

## Twitch Integration

### Authentication
- OAuth login with Twitch
- Secure token management
- Connection status monitoring

### Chat Commands
- **!hit** - Add a hit via chat (with permission levels)
- **!boss** - Mark boss defeated
- **!rename** - Rename current split
- Configurable command names
- Permission levels: Everyone, Followers, Subscribers, VIP, Moderators, Broadcaster

### Channel Points
- Create hit/boss/rename redemptions
- Link existing rewards to actions
- Automatic reward management

### Stream Integration
- **Auto Category** - Set Twitch game category on preset load
- **Title Templates** - Dynamic stream titles with variables:
  - `{game}` - Current game name
  - `{preset}` - Current preset name
  - `{split}` - Current split name
  - `{attempt}` - Attempt number
  - `{hits}` - Current hits
  - `{day}` - Run day

### Clips
- **Auto-Clip on Hit** - Automatically create clip when hit is taken
- **Manual Clips** - Create clips on demand
- **Post to Chat** - Share clip URL in chat

## Statistics

### Run Statistics
- Total attempts and completions
- Completion rate percentage
- Best, average, and worst hits
- Best and average times
- Current and best streaks
- No-hit run tracking

### Split Statistics
- Per-split hit averages
- Gold splits (best ever)
- Reset locations (where runs end most often)
- Hardest splits analysis

### Advanced Tracking
- Lifetime playtime tracking
- Daily play streaks
- Session time tracking
- Yearly statistics ("Wrapped" summaries)
- Practice mode separate stats
- Multi-run specific statistics

### Data Management
- Export to JSON
- Import from backup
- Clear statistics with confirmation
- Factory reset option

## Hotkeys

### Modes
- **Window Only** - Keys work only when app is focused
- **Global Shortcuts** - Work from any window (default)
- **Low-Level Hooks** - Work in games that bypass OS shortcuts (DS1, DS3)

### Configurable Actions
- Add Hit / Undo Hit
- Boss Defeated (Split)
- Previous Split
- Reset Run
- Start/Pause/Resume Timer
- Save Split (Practice)
- Load Split (Practice)

### Features
- Full modifier support (Ctrl, Alt, Shift)
- Numpad and special key support
- Mouse button support (Mouse4, Mouse5)
- USB device support (foot pedals, Stream Deck)

## Customization

### Themes
- Multiple built-in themes (Dark, Light, Midnight, Forest, Ocean, Sunset)
- Full custom color configuration
- Save and share custom themes

### Languages
- Multi-language UI support
- Community translations available
- Easy to add new languages via JSON files
- Currently supported: English, Spanish, Catalan, Galician, LOLCAT

### UI Scaling
- Adjustable counter scale (0.5x - 1.5x)
- DPI-aware rendering
- Responsive layout

## Plugin System

### Game Plugins (TOML)
- Define games with boss lists and presets
- Configure autosplitter memory patterns
- Specify save file locations
- Add recommended community tools
- Auto-update from repository

### SDK Plugins (Advanced)
- Custom UI components
- Native Rust/C modules
- JavaScript web plugins
- Permission-based access control
- Event system integration

## Data & Privacy

- **Local Storage** - All data stored locally
- **No Cloud Required** - Works completely offline
- **Export/Import** - Full data portability
- **Backup System** - Automatic config backups

## System Requirements

- **Windows** 10/11 (64-bit) - Full support
- **Linux** - AppImage with Proton autosplitter support
- **Disk Space** - ~50MB
- **Memory** - ~100MB RAM
