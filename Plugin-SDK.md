# Plugin SDK

Create dynamic plugins with custom UI and behavior using the NYA Core Plugin SDK.

## Overview

SDK plugins can:
- Add custom sidebar tabs
- Create reactive UI components
- Store persistent data
- React to application events
- Extend core functionality

## Plugin Structure

```
my-plugin/
├── manifest.toml       # Plugin metadata
├── view.html           # Main UI component
├── styles.css          # CSS styling
└── main.js             # JavaScript logic
```

## Manifest File

```toml
[plugin]
id = "my-plugin"
name = "My Plugin"
version = "1.0.0"
author = "Your Name"
description = "Plugin description"

[ui]
sidebar = true
icon = "puzzle"
entry = "view.html"
styles = ["styles.css"]
script = "main.js"
```

### Manifest Fields

| Field | Required | Description |
|-------|----------|-------------|
| `id` | Yes | Unique identifier (lowercase, hyphens) |
| `name` | Yes | Display name |
| `version` | Yes | Semantic version |
| `author` | Yes | Author name |
| `description` | No | Brief description |
| `ui.sidebar` | No | Show in sidebar |
| `ui.icon` | No | Sidebar icon |
| `ui.entry` | Yes | Main HTML file |
| `ui.styles` | No | CSS files array |
| `ui.script` | No | JavaScript entry |

## HTML Structure

```html
<div class="plugin-container">
  <h2>My Plugin</h2>
  <div id="content">
    <!-- Your UI here -->
  </div>
</div>
```

## JavaScript API

### Initialization

```javascript
// Wait for PluginHost
window.addEventListener('pluginHostReady', (event) => {
  const pluginHost = event.detail;
  initializePlugin(pluginHost);
});

function initializePlugin(pluginHost) {
  // Your plugin logic
}
```

### PluginHost Methods

#### Get Application State

```javascript
const state = await pluginHost.getState();
console.log(state.currentSplitName);
console.log(state.totalHits);
```

#### Listen to Events

```javascript
pluginHost.onEvent('hit', (data) => {
  console.log('Hit count:', data.count);
});

pluginHost.onEvent('split', (data) => {
  console.log('Split completed:', data.name);
});

pluginHost.onEvent('reset', () => {
  console.log('Run reset');
});
```

#### Send Events

```javascript
pluginHost.sendEvent('my_custom_event', {
  data: 'value'
});
```

#### Persistent Storage

```javascript
// Save data
await pluginHost.setStorage('key', 'value');
await pluginHost.setStorage('settings', { option: true });

// Load data
const value = await pluginHost.getStorage('key');
const settings = await pluginHost.getStorage('settings');
```

#### Call Commands

```javascript
await pluginHost.callCommand('add_hit', { count: 1 });
await pluginHost.callCommand('split');
```

### Available Events

| Event | Data | Description |
|-------|------|-------------|
| `hit` | `{ count, total }` | Hit added/removed |
| `split` | `{ index, name }` | Split completed |
| `reset` | `{}` | Run reset |
| `timer_start` | `{ time }` | Timer started |
| `timer_pause` | `{ time }` | Timer paused |
| `game_selected` | `{ gameId }` | Game changed |
| `state_update` | `{ state }` | Full state update |

## CSS Styling

```css
.plugin-container {
  padding: 16px;
  height: 100%;
}

/* Use CSS variables for theming */
.my-element {
  background: var(--background-secondary);
  color: var(--text-primary);
  border-radius: var(--border-radius);
}
```

### Available CSS Variables

- `--background-primary`
- `--background-secondary`
- `--text-primary`
- `--text-secondary`
- `--accent-color`
- `--border-radius`
- `--spacing-sm`, `--spacing-md`, `--spacing-lg`

## Example Plugin

### Note Tracker

**manifest.toml**
```toml
[plugin]
id = "note-tracker"
name = "Note Tracker"
version = "1.0.0"
author = "NYA Core"

[ui]
sidebar = true
icon = "note"
entry = "view.html"
styles = ["styles.css"]
script = "main.js"
```

**view.html**
```html
<div class="note-tracker">
  <h3>Run Notes</h3>
  <textarea id="notes" placeholder="Notes..."></textarea>
  <button id="save">Save</button>
</div>
```

**main.js**
```javascript
window.addEventListener('pluginHostReady', (event) => {
  const host = event.detail;

  const textarea = document.getElementById('notes');
  const saveBtn = document.getElementById('save');

  // Load saved notes
  host.getStorage('notes').then(notes => {
    if (notes) textarea.value = notes;
  });

  // Save on button click
  saveBtn.addEventListener('click', () => {
    host.setStorage('notes', textarea.value);
  });

  // Clear on reset
  host.onEvent('reset', () => {
    textarea.value = '';
    host.setStorage('notes', '');
  });
});
```

## Installation

1. Create plugin folder in `%APPDATA%/NYA Core/plugins/`
2. Add manifest.toml and files
3. Restart NYA Core
4. Plugin appears in sidebar

## Best Practices

1. **Unique IDs** - Use descriptive, unique plugin IDs
2. **Error Handling** - Always handle async errors
3. **Performance** - Avoid heavy operations on frequent events
4. **Theming** - Use CSS variables for consistent styling
5. **Storage** - Don't store excessive data
