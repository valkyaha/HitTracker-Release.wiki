# Hotkeys

NYA Core supports fully customizable hotkeys with multiple input modes for maximum compatibility.

## Default Hotkeys

### Counter Controls

| Action | Default Key | Description |
|--------|-------------|-------------|
| Add Hit | Numpad + | Increment hit counter |
| Undo Hit | Numpad - | Decrement hit counter |
| Boss Defeated | Numpad Enter | Mark boss defeated, advance split |
| Previous Split | Numpad / | Go back one split |
| Reset Run | Numpad * | Reset current run |

### Timer Controls

| Action | Default Key | Description |
|--------|-------------|-------------|
| Start/Pause Timer | Numpad 1 | Toggle timer on/off |
| Pause/Resume | Numpad 2 | Pause without reset |

### Practice Mode

| Action | Default Key | Description |
|--------|-------------|-------------|
| Save Split | Numpad 7 | Backup game save for current split |
| Load Split | Numpad 8 | Restore game save for current split |

## Hotkey Modes

NYA Core offers three hotkey modes to ensure compatibility with all games:

### Window Only

Keys work only when NYA Core is focused.

| Pros | Cons |
|------|------|
| No conflicts with games | Must alt-tab to use |
| Simple setup | Not ideal for streaming |

Best for: Testing, casual use

### Global Shortcuts (Default)

Keys work from any application using system hotkey registration.

| Pros | Cons |
|------|------|
| Works in most applications | Some games block system hotkeys |
| No admin required | May conflict with other apps |

Best for: Most users, games that don't block hotkeys

### Low-Level Hooks

Uses low-level keyboard hooks that work even in games that bypass OS shortcuts.

| Pros | Cons |
|------|------|
| Works in ALL games | May trigger antivirus |
| Bypasses game input blocking | Windows only |
| No conflicts possible | Requires admin (sometimes) |

Best for: Dark Souls 1, Dark Souls 3, games with Raw Input

**Games requiring Low-Level Hooks:**
- Dark Souls: Prepare to Die Edition
- Dark Souls Remastered
- Dark Souls III
- Some other games using Raw Input

## Configuring Hotkeys

### Setting a Hotkey

1. Go to Settings > Hotkeys
2. Find the action you want to configure
3. Click the current hotkey button
4. Press your desired key combination
5. The new hotkey is saved automatically

### Clearing a Hotkey

1. Click the hotkey button
2. Press Escape or Backspace
3. Hotkey is removed (action has no hotkey)

### Changing Hotkey Mode

1. Go to Settings > Hotkeys
2. Select mode from dropdown:
   - Window Only
   - Global Shortcuts
   - Low-Level Hooks
3. Hotkeys update immediately

## Supported Keys

### Standard Keys

| Category | Keys |
|----------|------|
| Letters | A-Z |
| Numbers | 0-9 |
| Function | F1-F24 |
| Navigation | Arrow keys, Home, End, Page Up/Down |
| Editing | Insert, Delete, Backspace |

### Numpad Keys

| Key | Code |
|-----|------|
| Numpad 0-9 | Num0-Num9 |
| Numpad + | NumAdd |
| Numpad - | NumSubtract |
| Numpad * | NumMultiply |
| Numpad / | NumDivide |
| Numpad Enter | NumEnter |
| Numpad . | NumDecimal |

### Modifier Combinations

Combine modifiers with any key:

| Modifier | Example |
|----------|---------|
| Ctrl | Ctrl+H |
| Alt | Alt+S |
| Shift | Shift+R |
| Multiple | Ctrl+Shift+P |

### Special Keys

| Category | Keys |
|----------|------|
| Media | Play, Pause, Stop, Next, Previous |
| Mouse | Mouse4, Mouse5 (side buttons) |
| System | Print Screen, Scroll Lock, Pause |

## External Devices

### USB Foot Pedals

Foot pedals register as keyboard input:

1. Plug in foot pedal
2. Configure pedal's software to send a key
3. Set that key as your hotkey in NYA Core

**Recommended:**
- Triple foot pedal for Hit/Undo/Split
- Single pedal for hands-free splitting

### Stream Deck

Elgato Stream Deck integration:

1. In Stream Deck software, add "Hotkey" action
2. Set the hotkey to match NYA Core's hotkey
3. Press Stream Deck button to trigger

**Recommended layouts:**
- Hit Counter row
- Timer controls row
- Game selection buttons

### Gaming Keypads

Razer Tartarus, Logitech G13, etc.:

1. Configure keypad keys to send keyboard input
2. Map to NYA Core hotkeys
3. Use with Low-Level Hooks if needed

## Troubleshooting

### Hotkeys Not Working

**In Window Only mode:**
- Ensure NYA Core is focused
- Try clicking on the app window

**In Global mode:**
1. Check for conflicts with other apps
2. Try different keys
3. Close apps that might capture the key
4. Check if game uses the same hotkey

**In Low-Level mode:**
1. Run NYA Core as Administrator
2. Check antivirus isn't blocking
3. Restart the application
4. Try Window mode temporarily

### Conflicts with Other Applications

Common conflicts:

| App | Keys Often Used |
|-----|-----------------|
| Discord | Various F-keys, media keys |
| OBS | F1-F12, numpad |
| Steam Overlay | Shift+Tab, F12 |
| Windows | Win+keys, Ctrl+Alt+Del |

**Resolution:**
1. Change NYA Core hotkey
2. Change other app's hotkey
3. Use different key combinations

### Hotkeys Working Intermittently

1. **Game focus** - Some games capture input intermittently
2. **Mode selection** - Try Low-Level Hooks
3. **Background apps** - Close unnecessary applications
4. **Key repeat** - Increase debounce time

### High Latency

If hotkeys feel delayed:

1. Close resource-intensive applications
2. Lower the debounce time in settings
3. Update NYA Core to latest version
4. Check CPU usage during gameplay

## Complete Action List

### Core Counter

| Action | Description |
|--------|-------------|
| Add Hit | Increment hit counter by 1 |
| Undo Hit | Decrement hit counter by 1 |
| Boss Defeated | Complete current split, advance |
| Previous Split | Go back one split |
| Reset Run | Reset all progress, start fresh |

### Timer

| Action | Description |
|--------|-------------|
| Start Timer | Begin timing (if stopped) |
| Pause Timer | Pause timing (keeps time) |
| Resume Timer | Continue from pause |
| Toggle Timer | Start if stopped, pause if running |

### Practice Mode

| Action | Description |
|--------|-------------|
| Toggle Practice | Enable/disable practice mode |
| Save Split | Backup game save at current split |
| Load Split | Restore game save at current split |

### Multi-Run

| Action | Description |
|--------|-------------|
| Next Game | Advance to next game in queue |
| Previous Game | Return to previous game |

## Tips

### Ergonomic Setup

- Use numpad for one-handed control
- Foot pedals free both hands for gaming
- Stream Deck provides visual feedback
- Consider split keyboard for comfort

### Recommended Configurations

**Right-handed (numpad)**
- Numpad +: Add Hit
- Numpad -: Undo
- Numpad Enter: Split
- Numpad *: Reset
- Numpad /: Previous Split

**Left-handed (function keys)**
- F1: Add Hit
- F2: Undo
- F3: Split
- F4: Reset
- F5: Previous Split

**Minimalist (three keys)**
- One key: Add Hit
- One key: Split
- Foot pedal: Reset

### Profile Management

Create profiles for different games:

1. Configure your preferred hotkeys
2. Save current configuration
3. Create profiles per game/situation
4. Load appropriate profile before streaming

### Game-Specific Notes

**Dark Souls 1/3:**
- Require Low-Level Hooks
- Avoid keys used in-game

**Elden Ring:**
- Global Shortcuts usually work
- Avoid Steam Overlay keys

**Sekiro:**
- Global Shortcuts work
- Avoid conflict with prosthetic tool keys
