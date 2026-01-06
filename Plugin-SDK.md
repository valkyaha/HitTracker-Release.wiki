# Plugin SDK

The NYA Core Plugin SDK enables developers to create dynamic plugins with custom UI, native code execution, and deep application integration.

## Overview

SDK plugins can:
- Add custom sidebar tabs and views
- Execute native Rust/C code via FFI
- Store persistent data
- React to application events
- Read/write application state
- Access game memory for autosplitters
- Communicate with other plugins

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    NYA Core Application                  │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐ │
│  │   Frontend  │  │   Bridge    │  │  Plugin SDK Mgr │ │
│  │  (JS/HTML)  │◄─┤   (FFI)     ├─►│     (Rust)      │ │
│  └─────────────┘  └─────────────┘  └─────────────────┘ │
│         ▲                                    │          │
│         │              ┌─────────────────────┼──────┐   │
│         │              │     Plugin Runtime  │      │   │
│         │              │  ┌─────────────────┐│      │   │
│         └──────────────┼──│  UI Component   ││      │   │
│                        │  │  (HTML/CSS/JS)  ││      │   │
│                        │  └─────────────────┘│      │   │
│                        │  ┌─────────────────┐│      │   │
│                        │  │ Native Library  ││      │   │
│                        │  │   (DLL/SO)      ││      │   │
│                        │  └─────────────────┘│      │   │
│                        └─────────────────────┴──────┘   │
└─────────────────────────────────────────────────────────┘
```

## Plugin Structure

```
my-plugin/
├── manifest.toml       # Plugin metadata and configuration
├── view.html           # Main UI component
├── styles.css          # CSS styling
├── main.js             # JavaScript logic
└── native/             # Optional native code
    └── plugin.dll      # Compiled native library
```

---

## Manifest Reference

### Complete Manifest Example

```toml
[plugin]
id = "my-plugin"
name = "My Awesome Plugin"
version = "1.0.0"
author = "Developer Name"
description = "A comprehensive plugin example"
icon = "puzzle"

[native]
enabled = true
library = "native/plugin.dll"
entry_symbol = "plugin_init"
abi_version = 1
checksum = "sha256:abc123..."

[ui]
enabled = true
entry = "view.html"
styles = ["styles.css", "theme.css"]
script = "main.js"

[[ui.views]]
id = "main"
name = "Main View"
component = "view.html"
sidebar = true
icon = "home"

[[ui.views]]
id = "settings"
name = "Settings"
component = "settings.html"
sidebar = false

[[ui.widgets]]
id = "counter-widget"
name = "Counter Widget"
component = "widgets/counter.html"
target = "counter"
position = "after"

[permissions.filesystem]
read = ["plugins/my-plugin/**", "config/*.json"]
write = ["plugins/my-plugin/data/**"]

[permissions.network]
allowed_hosts = ["api.example.com", "*.github.com"]
denied_hosts = ["malware.com"]

[permissions.state]
read = ["current_run.*", "settings.theme"]
write = ["plugins.my-plugin.*"]

[permissions.commands]
allowed = ["get_current_state", "add_hit", "split"]

[permissions.memory]
enabled = true
process_patterns = ["DarkSoulsIII.exe", "eldenring.exe"]

[permissions.events]
subscribe = ["hit:*", "split:*", "state:changed"]
emit = ["my-plugin:*"]

[[commands]]
name = "get_data"
description = "Get plugin data"

[[commands]]
name = "process_input"
description = "Process user input"
```

### Manifest Sections

#### [plugin] - Required
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | string | Yes | Unique identifier (lowercase, hyphens) |
| name | string | Yes | Display name |
| version | string | Yes | Semantic version (x.y.z) |
| author | string | Yes | Author name |
| description | string | No | Brief description |
| icon | string | No | Sidebar icon name |

#### [native] - Optional
| Field | Type | Description |
|-------|------|-------------|
| enabled | bool | Enable native code execution |
| library | string | Path to native library (.dll/.so) |
| entry_symbol | string | Entry function name |
| abi_version | int | ABI version (currently 1) |
| checksum | string | SHA256 checksum for verification |

#### [ui] - Optional
| Field | Type | Description |
|-------|------|-------------|
| enabled | bool | Enable UI components |
| entry | string | Main HTML file |
| styles | array | CSS files to load |
| script | string | JavaScript entry point |

#### [[ui.views]] - View Definitions
| Field | Type | Description |
|-------|------|-------------|
| id | string | View identifier |
| name | string | Display name |
| component | string | HTML file path |
| sidebar | bool | Show in sidebar |
| icon | string | Sidebar icon |

#### [[ui.widgets]] - Widget Definitions
| Field | Type | Description |
|-------|------|-------------|
| id | string | Widget identifier |
| name | string | Display name |
| component | string | HTML file path |
| target | string | Target location |
| position | string | "before" or "after" |

---

## JavaScript SDK

### Initialization

```javascript
// Wait for PluginHost to be ready
window.addEventListener('pluginHostReady', (event) => {
  const host = event.detail;
  initializePlugin(host);
});

async function initializePlugin(host) {
  // Plugin initialization code
  host.info('Plugin initialized');

  // Subscribe to events
  const unsubscribe = host.subscribe('hit:added', (data) => {
    console.log('Hit added:', data);
  });

  // Read initial state
  const state = await host.readState('current_run');
  console.log('Current run:', state);
}
```

### PluginHost API

#### State Access

```javascript
// Read state using dot-notation paths
const splits = await host.readState('current_run.splits');
const timer = await host.readState('current_run.timer');
const settings = await host.readState('settings.theme');

// Write state (restricted paths only)
await host.writeState('plugins.my-plugin.lastAccess', Date.now());
await host.writeState('plugins.my-plugin.settings', {
  enabled: true,
  option: 'value'
});
```

**Available State Paths:**
| Path | Description |
|------|-------------|
| `current_run` | Current run data |
| `current_run.splits` | Split array |
| `current_run.timer` | Timer state |
| `current_run.hits` | Current hits |
| `current_run.total_hits` | Total hits |
| `settings.*` | Application settings |
| `plugins.*` | Plugin-specific storage |

#### Event System

```javascript
// Subscribe to events
const unsubscribe = host.subscribe('hit:added', (data) => {
  console.log('Hits:', data.count, 'Total:', data.total);
});

// Multiple subscriptions
host.subscribe('split:completed', handleSplit);
host.subscribe('run:reset', handleReset);
host.subscribe('state:changed', handleStateChange);

// Unsubscribe when done
unsubscribe();

// Emit custom events
await host.emit('my-plugin:data-updated', {
  timestamp: Date.now(),
  value: 42
});
```

**Available Events:**
| Event | Payload | Description |
|-------|---------|-------------|
| `hit:added` | `{ count, total, splitIndex }` | Hit was added |
| `hit:undone` | `{ count, total, splitIndex }` | Hit was undone |
| `split:completed` | `{ index, name, hits, time }` | Split completed |
| `run:reset` | `{}` | Run was reset |
| `timer:started` | `{ time }` | Timer started |
| `timer:stopped` | `{ time }` | Timer stopped |
| `state:changed` | `{ path, value }` | State changed |
| `game:selected` | `{ gameId, name }` | Game selected |
| `preset:loaded` | `{ presetId, name }` | Preset loaded |
| `splits:changed` | `{ splits }` | Splits modified |

#### Command Invocation

```javascript
// Invoke commands on other plugins
const result = await host.invokeCommand('other-plugin', 'getData', {
  param: 'value'
});

// Handle errors
try {
  await host.invokeCommand('plugin', 'command', args);
} catch (error) {
  host.error('Command failed: ' + error.message);
}
```

#### Logging

```javascript
host.debug('Debug message');  // Level 4
host.info('Info message');    // Level 2
host.warn('Warning message'); // Level 1
host.error('Error message');  // Level 0
```

#### Cleanup

```javascript
// Clean up all subscriptions
host.destroy();
```

### PluginManager API

```javascript
// Access via global
const manager = globalThis.pluginManager;

// Get all plugins
const plugins = await manager.getPlugins();

// Get specific manifest
const manifest = await manager.getManifest('plugin-id');

// Get plugins directory
const dir = await manager.getPluginsDir();

// Load UI component
await manager.loadComponent('plugin-id', 'view.html', containerElement);

// Get registered views
const views = manager.getViews();

// Get widgets for target
const widgets = manager.getWidgetsForTarget('counter');
```

---

## Rust Native SDK

### Crate Setup

Add to `Cargo.toml`:

```toml
[dependencies]
nyacore-plugin-sdk = { path = "path/to/sdk" }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
```

### Plugin Trait

```rust
use nyacore_plugin_sdk::{
    Plugin, PluginHostHandle, MemoryReaderHandle,
    Event, PluginError, LogLevel,
    export_plugin,
};

pub struct MyPlugin {
    host: Option<PluginHostHandle>,
    memory: Option<MemoryReaderHandle>,
}

impl Plugin for MyPlugin {
    fn new() -> Self {
        Self {
            host: None,
            memory: None,
        }
    }

    fn on_init(
        &mut self,
        host: PluginHostHandle,
        memory: Option<MemoryReaderHandle>
    ) -> Result<(), PluginError> {
        self.host = Some(host);
        self.memory = memory;

        if let Some(ref host) = self.host {
            host.log_info("MyPlugin initialized");
        }

        Ok(())
    }

    fn on_shutdown(&mut self) -> Result<(), PluginError> {
        if let Some(ref host) = self.host {
            host.log_info("MyPlugin shutting down");
        }
        Ok(())
    }

    fn on_event(&mut self, event: Event) -> Result<(), PluginError> {
        match event.event_type.as_str() {
            "hit:added" => {
                // Handle hit event
            }
            "split:completed" => {
                // Handle split event
            }
            _ => {}
        }
        Ok(())
    }

    fn on_tick(&mut self, delta_ms: u64) -> Result<(), PluginError> {
        // Called every frame (use for polling)
        Ok(())
    }

    fn handle_command(
        &mut self,
        command: &str,
        args: &str
    ) -> Result<String, PluginError> {
        match command {
            "getData" => {
                Ok(serde_json::json!({ "data": "value" }).to_string())
            }
            _ => Err(PluginError::CommandNotFound(command.to_string()))
        }
    }
}

// Export the plugin
export_plugin!(MyPlugin);
```

### PluginHostHandle Methods

```rust
impl PluginHostHandle {
    // Invoke Tauri commands
    pub fn invoke<T, R>(&self, command: &str, args: T) -> Result<R, PluginError>
    where
        T: Serialize,
        R: DeserializeOwned;

    // Emit events
    pub fn emit<T: Serialize>(&self, event_type: &str, payload: T) -> Result<(), PluginError>;

    // Read application state
    pub fn read_state<R: DeserializeOwned>(&self, path: &str) -> Result<R, PluginError>;

    // Write application state
    pub fn write_state<T: Serialize>(&self, path: &str, value: T) -> Result<(), PluginError>;

    // Logging
    pub fn log_error(&self, message: &str);
    pub fn log_warn(&self, message: &str);
    pub fn log_info(&self, message: &str);
    pub fn log_debug(&self, message: &str);
    pub fn log_trace(&self, message: &str);
}
```

### MemoryReaderHandle Methods

```rust
impl MemoryReaderHandle {
    // Process attachment
    pub fn attach(&self, process_name: &str) -> Result<(), PluginError>;
    pub fn detach(&self) -> Result<(), PluginError>;
    pub fn is_attached(&self) -> bool;

    // Memory reading
    pub fn read<T: Copy>(&self, address: usize) -> Result<T, PluginError>;
    pub fn read_bytes(&self, address: usize, size: usize) -> Result<Vec<u8>, PluginError>;
    pub fn read_string(&self, address: usize, max_len: usize) -> Result<String, PluginError>;
    pub fn read_wstring(&self, address: usize, max_len: usize) -> Result<String, PluginError>;

    // Pointer operations
    pub fn follow_pointer_chain(&self, base: usize, offsets: &[usize]) -> Result<usize, PluginError>;

    // Pattern scanning
    pub fn scan_pattern(&self, pattern: &str) -> Result<usize, PluginError>;

    // Module info
    pub fn get_module_base(&self, module_name: &str) -> Result<usize, PluginError>;

    // Bit reading (for event flags)
    pub fn read_bit(&self, address: usize, bit_index: u32) -> Result<bool, PluginError>;
}
```

### Standard Events

```rust
use nyacore_plugin_sdk::events;

// Event type constants
events::HIT_ADDED        // "hit:added"
events::HIT_UNDONE       // "hit:undone"
events::SPLIT_COMPLETED  // "split:completed"
events::STATE_CHANGED    // "state:changed"
events::RUN_RESET        // "run:reset"
events::TIMER_STARTED    // "timer:started"
events::TIMER_STOPPED    // "timer:stopped"
events::GAME_SELECTED    // "game:selected"
events::SPLITS_CHANGED   // "splits:changed"
```

### Error Types

```rust
pub enum PluginError {
    CommandNotFound(String),
    PermissionDenied(String),
    SerializationError(String),
    MemoryError(String),
    ProcessNotAttached,
    InvalidArgument(String),
    StateError(String),
    NetworkError(String),
    IoError(String),
    InitFailed(String),
    Custom(String),
}
```

### FFI Types

```rust
// Result type for FFI
#[repr(C)]
pub struct PluginResultFFI {
    pub success: bool,
    pub error_code: i32,
    pub error_message: *const c_char,
}

// Plugin metadata
#[repr(C)]
pub struct PluginMetadataFFI {
    pub api_version: u32,
    pub plugin_id: *const c_char,
    pub plugin_name: *const c_char,
    pub plugin_version: *const c_char,
}

// Event data
#[repr(C)]
pub struct EventDataFFI {
    pub event_type: *const c_char,
    pub payload_json: *const c_char,
    pub payload_len: usize,
}

// Host interface
#[repr(C)]
pub struct PluginHostFFI {
    pub invoke_command: extern "C" fn(...) -> PluginResultFFI,
    pub emit_event: extern "C" fn(...) -> PluginResultFFI,
    pub read_state: extern "C" fn(...) -> PluginResultFFI,
    pub write_state: extern "C" fn(...) -> PluginResultFFI,
    pub log: extern "C" fn(...),
    pub free_string: extern "C" fn(*mut c_char),
}
```

---

## Permissions System

### Filesystem Permissions

```toml
[permissions.filesystem]
read = [
    "plugins/my-plugin/**",      # All files in plugin dir
    "config/*.json",             # Config JSON files
    "assets/images/*.png"        # Specific images
]
write = [
    "plugins/my-plugin/data/**"  # Only data subdirectory
]
```

### Network Permissions

```toml
[permissions.network]
allowed_hosts = [
    "api.example.com",           # Specific host
    "*.github.com",              # Wildcard subdomain
    "cdn.jsdelivr.net"
]
denied_hosts = [
    "malware.com",
    "*.tracking.com"
]
```

### State Permissions

```toml
[permissions.state]
read = [
    "current_run.*",             # All current run data
    "settings.theme",            # Specific setting
    "games.*.name"               # Game names only
]
write = [
    "plugins.my-plugin.*"        # Plugin's own storage only
]
```

### Command Permissions

```toml
[permissions.commands]
allowed = [
    "get_current_state",
    "get_splits",
    "add_hit",
    "undo_hit",
    "split",
    "reset_run"
]
```

### Memory Permissions

```toml
[permissions.memory]
enabled = true
process_patterns = [
    "DarkSoulsIII.exe",
    "DarkSoulsII.exe",
    "sekiro.exe",
    "eldenring.exe"
]
```

### Event Permissions

```toml
[permissions.events]
subscribe = [
    "hit:*",                     # All hit events
    "split:*",                   # All split events
    "state:changed",
    "timer:*"
]
emit = [
    "my-plugin:*"                # Only plugin-prefixed events
]
```

---

## UI Development

### HTML Structure

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="plugin-container">
        <header class="plugin-header">
            <h2>My Plugin</h2>
        </header>

        <main class="plugin-content">
            <div id="data-display"></div>
            <button id="action-btn">Action</button>
        </main>

        <footer class="plugin-footer">
            <span class="status" id="status">Ready</span>
        </footer>
    </div>

    <script src="main.js"></script>
</body>
</html>
```

### CSS Theming

```css
/* Use CSS variables for theme consistency */
.plugin-container {
    padding: 16px;
    height: 100%;
    background: var(--background-primary, #1a1a2e);
    color: var(--text-primary, #ffffff);
    font-family: var(--font-family, 'Segoe UI', sans-serif);
}

.plugin-header {
    border-bottom: 1px solid var(--border-color, #2a2a4a);
    padding-bottom: 12px;
    margin-bottom: 16px;
}

.plugin-header h2 {
    color: var(--accent-color, #00bcd4);
    margin: 0;
    font-size: 18px;
}

.plugin-content {
    flex: 1;
}

button {
    background: var(--accent-color, #00bcd4);
    color: white;
    border: none;
    padding: 8px 16px;
    border-radius: var(--border-radius, 4px);
    cursor: pointer;
    transition: opacity 0.2s;
}

button:hover {
    opacity: 0.8;
}

.status {
    color: var(--text-secondary, #888);
    font-size: 12px;
}
```

### Available CSS Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `--background-primary` | #1a1a2e | Main background |
| `--background-secondary` | #16213e | Secondary background |
| `--text-primary` | #ffffff | Primary text |
| `--text-secondary` | #888888 | Secondary text |
| `--accent-color` | #00bcd4 | Accent/highlight |
| `--success-color` | #4ecca3 | Success state |
| `--warning-color` | #ffc107 | Warning state |
| `--error-color` | #ff6b6b | Error state |
| `--border-color` | #2a2a4a | Border color |
| `--border-radius` | 8px | Border radius |
| `--font-family` | 'Segoe UI' | Font family |

---

## Example: Complete Note Tracker Plugin

### manifest.toml

```toml
[plugin]
id = "note-tracker"
name = "Note Tracker"
version = "1.0.0"
author = "NYA Core"
description = "Track notes during your runs"
icon = "note"

[ui]
enabled = true
entry = "view.html"
styles = ["styles.css"]
script = "main.js"

[[ui.views]]
id = "notes"
name = "Notes"
component = "view.html"
sidebar = true
icon = "note"

[permissions.state]
read = ["current_run.splits"]
write = ["plugins.note-tracker.*"]

[permissions.events]
subscribe = ["split:completed", "run:reset", "preset:loaded"]
emit = ["note-tracker:*"]
```

### view.html

```html
<div class="note-tracker">
    <div class="header">
        <h3>Run Notes</h3>
        <span class="split-name" id="current-split">-</span>
    </div>

    <div class="notes-container">
        <textarea id="notes" placeholder="Add notes for this split..."></textarea>
    </div>

    <div class="actions">
        <button id="save-btn">Save</button>
        <button id="clear-btn" class="secondary">Clear</button>
    </div>

    <div class="history" id="history"></div>
</div>
```

### styles.css

```css
.note-tracker {
    display: flex;
    flex-direction: column;
    height: 100%;
    padding: 16px;
    gap: 16px;
}

.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.header h3 {
    margin: 0;
    color: var(--accent-color);
}

.split-name {
    color: var(--text-secondary);
    font-size: 14px;
}

.notes-container {
    flex: 1;
}

textarea {
    width: 100%;
    height: 150px;
    background: var(--background-secondary);
    border: 1px solid var(--border-color);
    border-radius: var(--border-radius);
    color: var(--text-primary);
    padding: 12px;
    resize: vertical;
    font-family: inherit;
}

.actions {
    display: flex;
    gap: 8px;
}

button {
    flex: 1;
    padding: 10px;
    background: var(--accent-color);
    color: white;
    border: none;
    border-radius: var(--border-radius);
    cursor: pointer;
}

button.secondary {
    background: transparent;
    border: 1px solid var(--border-color);
    color: var(--text-secondary);
}

.history {
    max-height: 200px;
    overflow-y: auto;
}

.history-item {
    padding: 8px;
    background: var(--background-secondary);
    border-radius: 4px;
    margin-bottom: 4px;
    font-size: 12px;
}

.history-item .split {
    color: var(--accent-color);
    font-weight: bold;
}
```

### main.js

```javascript
window.addEventListener('pluginHostReady', (event) => {
    const host = event.detail;
    const STORAGE_KEY = 'note-tracker-data';

    // DOM elements
    const textarea = document.getElementById('notes');
    const saveBtn = document.getElementById('save-btn');
    const clearBtn = document.getElementById('clear-btn');
    const splitName = document.getElementById('current-split');
    const historyEl = document.getElementById('history');

    let currentSplit = null;
    let notes = {};

    // Load saved notes
    async function loadNotes() {
        try {
            const saved = await host.readState('plugins.note-tracker.notes');
            if (saved) {
                notes = saved;
            }
        } catch (e) {
            // Use localStorage fallback
            const local = localStorage.getItem(STORAGE_KEY);
            if (local) {
                notes = JSON.parse(local);
            }
        }
        updateHistory();
    }

    // Save notes
    async function saveNotes() {
        if (!currentSplit) return;

        notes[currentSplit] = textarea.value;

        try {
            await host.writeState('plugins.note-tracker.notes', notes);
        } catch (e) {
            localStorage.setItem(STORAGE_KEY, JSON.stringify(notes));
        }

        await host.emit('note-tracker:saved', {
            split: currentSplit,
            note: textarea.value
        });

        host.info(`Note saved for ${currentSplit}`);
        updateHistory();
    }

    // Update current split
    async function updateCurrentSplit() {
        try {
            const state = await host.readState('current_run');
            if (state && state.splits && state.current_split_index !== undefined) {
                const split = state.splits[state.current_split_index];
                if (split) {
                    currentSplit = split.name;
                    splitName.textContent = currentSplit;
                    textarea.value = notes[currentSplit] || '';
                }
            }
        } catch (e) {
            host.error('Failed to get current split: ' + e.message);
        }
    }

    // Update history display
    function updateHistory() {
        const entries = Object.entries(notes)
            .filter(([_, note]) => note.trim())
            .map(([split, note]) => `
                <div class="history-item">
                    <span class="split">${split}:</span> ${note.substring(0, 50)}${note.length > 50 ? '...' : ''}
                </div>
            `)
            .join('');

        historyEl.innerHTML = entries || '<div class="history-item">No notes yet</div>';
    }

    // Event handlers
    saveBtn.addEventListener('click', saveNotes);

    clearBtn.addEventListener('click', () => {
        textarea.value = '';
        if (currentSplit) {
            delete notes[currentSplit];
            saveNotes();
        }
    });

    // Subscribe to events
    host.subscribe('split:completed', (data) => {
        host.info(`Split completed: ${data.name}`);
        updateCurrentSplit();
    });

    host.subscribe('run:reset', () => {
        host.info('Run reset');
        notes = {};
        textarea.value = '';
        updateHistory();
    });

    host.subscribe('preset:loaded', () => {
        notes = {};
        textarea.value = '';
        loadNotes();
        updateCurrentSplit();
    });

    // Initialize
    loadNotes();
    updateCurrentSplit();
    host.info('Note Tracker initialized');
});
```

---

## Installation

### Manual Installation

1. Create plugin folder:
   ```
   %APPDATA%/NYA Core/plugins/my-plugin/
   ```

2. Add your files:
   - `manifest.toml`
   - UI files (HTML/CSS/JS)
   - Native library (optional)

3. Restart NYA Core

4. Plugin appears in sidebar

### From Repository

1. Settings > Plugins
2. Click "Browse Plugins"
3. Find and install plugin
4. Restart NYA Core

---

## Best Practices

1. **Unique IDs** - Use descriptive, hyphenated IDs
2. **Error Handling** - Always wrap async calls in try/catch
3. **Permission Scope** - Request minimal permissions
4. **Performance** - Avoid heavy operations in `on_tick`
5. **Cleanup** - Call `host.destroy()` when unloading
6. **Theming** - Use CSS variables for consistency
7. **Storage** - Use state API for persistence
8. **Events** - Prefix custom events with plugin ID
9. **Logging** - Use appropriate log levels
10. **Testing** - Test with permission restrictions

---

## Debugging

### Browser DevTools

1. Open NYA Core
2. Press F12 for DevTools
3. Check Console for errors
4. Inspect plugin elements

### Logging

```javascript
// Check browser console
host.debug('Detailed info');
host.info('General info');
host.warn('Warning');
host.error('Error');
```

### Common Issues

| Issue | Solution |
|-------|----------|
| Plugin not loading | Check manifest.toml syntax |
| Events not firing | Verify event permissions |
| State access denied | Check state permissions |
| UI not showing | Verify ui.entry path |
| Native crash | Check ABI version match |
