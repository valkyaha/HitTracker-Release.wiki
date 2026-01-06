# API Reference

Complete reference for NYA Core APIs including HTTP, WebSocket, Tauri commands, and Plugin SDK.

---

## HTTP API

Base URL: `http://localhost:8085` (port configurable)

### Endpoints

#### GET /api/state

Returns complete application state.

**Response:**
```json
{
  "currentSplitIndex": 2,
  "currentSplitName": "Vordt",
  "currentSplitHits": 3,
  "totalHits": 15,
  "timer": "12:34.567",
  "timerState": "running",
  "status": "active",
  "splits": [
    {
      "id": "iudex_gundyr",
      "name": "Iudex Gundyr",
      "hits": 5,
      "pbHits": 3,
      "goldHits": 2,
      "completed": true,
      "current": false,
      "imageUrl": "asset://..."
    }
  ],
  "gameName": "Dark Souls III",
  "presetName": "All Bosses",
  "pbTotalHits": 45,
  "pbDelta": "+3",
  "aheadBehind": "behind",
  "multiRun": {
    "active": false,
    "games": [],
    "currentIndex": 0,
    "totalHits": 0,
    "totalTime": "00:00.000"
  },
  "practiceMode": false
}
```

#### GET /api/splits

Returns split list with details.

**Response:**
```json
{
  "splits": [
    {
      "id": "iudex_gundyr",
      "name": "Iudex Gundyr",
      "hits": 5,
      "pbHits": 3,
      "goldHits": 2,
      "completed": true,
      "current": false,
      "time": "02:34.567"
    }
  ],
  "totalSplits": 19,
  "completedSplits": 5,
  "currentIndex": 5
}
```

#### GET /api/timer

Returns timer state.

**Response:**
```json
{
  "elapsed": 754567,
  "formatted": "12:34.567",
  "state": "running",
  "startTime": 1699123456789,
  "splits": [
    { "name": "Iudex Gundyr", "time": "02:34.567" },
    { "name": "Vordt", "time": "05:12.345" }
  ]
}
```

#### GET /api/game

Returns current game info.

**Response:**
```json
{
  "id": "dark-souls-3",
  "name": "Dark Souls III",
  "preset": "all_bosses",
  "presetName": "All Bosses",
  "totalBosses": 19,
  "hasAutosplitter": true
}
```

#### POST /api/action

Trigger actions remotely.

**Request:**
```json
{
  "action": "hit",
  "value": 1
}
```

**Available Actions:**

| Action | Value | Description |
|--------|-------|-------------|
| `hit` | number | Add/remove hits (negative to remove) |
| `split` | - | Complete current split |
| `prev_split` | - | Go to previous split |
| `reset` | - | Reset current run |
| `timer_start` | - | Start timer |
| `timer_pause` | - | Pause timer |
| `timer_reset` | - | Reset timer |
| `practice_toggle` | - | Toggle practice mode |

**Response:**
```json
{
  "success": true,
  "state": { ... }
}
```

#### GET /overlay/*

Serve overlay HTML pages.

| Path | Description |
|------|-------------|
| `/overlay/counter` | Hit counter overlay |
| `/overlay/splits` | Splits list overlay |
| `/overlay/progress` | Progress bar overlay |
| `/overlay/tabs` | Game tabs overlay |
| `/overlay/status` | Status display overlay |
| `/overlay/composite` | All-in-one overlay |
| `/overlay/preview` | Preview/editor |

---

## WebSocket API

Connect to: `ws://localhost:8085/ws`

### Connection

```javascript
const ws = new WebSocket('ws://localhost:8085/ws');

ws.onopen = () => {
  console.log('Connected');
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('Event:', data.type, data.data);
};
```

### Events

#### state_update

Full state changed.

```json
{
  "type": "state_update",
  "data": {
    "currentSplitIndex": 2,
    "currentSplitHits": 3,
    "totalHits": 15,
    ...
  }
}
```

#### hit

Hit count changed.

```json
{
  "type": "hit",
  "data": {
    "count": 1,
    "splitHits": 4,
    "totalHits": 16,
    "splitIndex": 2
  }
}
```

#### split

Split changed.

```json
{
  "type": "split",
  "data": {
    "previousIndex": 2,
    "currentIndex": 3,
    "previousName": "Vordt",
    "currentName": "Cursed Greatwood",
    "previousHits": 3
  }
}
```

#### timer

Timer state changed.

```json
{
  "type": "timer",
  "data": {
    "state": "running",
    "elapsed": 754567,
    "formatted": "12:34.567"
  }
}
```

#### reset

Run was reset.

```json
{
  "type": "reset",
  "data": {}
}
```

#### game_changed

Game or preset changed.

```json
{
  "type": "game_changed",
  "data": {
    "gameId": "dark-souls-3",
    "gameName": "Dark Souls III",
    "presetId": "all_bosses",
    "presetName": "All Bosses"
  }
}
```

---

## Tauri Commands

Commands available from the frontend JavaScript.

### Counter Commands

#### get_current_state

Get complete application state.

```javascript
const state = await Tauri.invoke('get_current_state');
```

**Returns:** Complete state object

#### add_hit

Add hits to current split.

```javascript
await Tauri.invoke('add_hit', { count: 1 });
```

| Parameter | Type | Description |
|-----------|------|-------------|
| count | number | Hits to add (default: 1) |

#### undo_hit

Remove hits from current split.

```javascript
await Tauri.invoke('undo_hit', { count: 1 });
```

| Parameter | Type | Description |
|-----------|------|-------------|
| count | number | Hits to remove (default: 1) |

#### split

Complete current split and advance.

```javascript
await Tauri.invoke('split');
```

#### previous_split

Go back to previous split.

```javascript
await Tauri.invoke('previous_split');
```

#### reset_run

Reset current run to beginning.

```javascript
await Tauri.invoke('reset_run');
```

#### set_split_hits

Set exact hit count for a split.

```javascript
await Tauri.invoke('set_split_hits', {
  splitIndex: 2,
  hits: 5
});
```

### Game Commands

#### list_games

Get all available games.

```javascript
const games = await Tauri.invoke('list_games');
```

**Returns:**
```json
[
  {
    "id": "dark-souls-3",
    "name": "Dark Souls III",
    "hasAutosplitter": true,
    "presetCount": 3
  }
]
```

#### get_game_details

Get detailed game information.

```javascript
const details = await Tauri.invoke('get_game_details', {
  gameId: 'dark-souls-3'
});
```

**Returns:**
```json
{
  "id": "dark-souls-3",
  "name": "Dark Souls III",
  "author": "NYA Core Team",
  "version": "1.0.0",
  "bosses": [...],
  "presets": [...],
  "hasAutosplitter": true
}
```

#### select_game

Select a game.

```javascript
await Tauri.invoke('select_game', { gameId: 'dark-souls-3' });
```

#### select_preset

Select a preset for current game.

```javascript
await Tauri.invoke('select_preset', { presetId: 'all_bosses' });
```

#### get_game_bosses

Get boss list for a game.

```javascript
const bosses = await Tauri.invoke('get_game_bosses', {
  gameId: 'dark-souls-3'
});
```

### Split Commands

#### get_splits

Get current splits.

```javascript
const splits = await Tauri.invoke('get_splits');
```

#### add_split

Add a new split.

```javascript
await Tauri.invoke('add_split', {
  name: 'New Boss',
  index: 5,
  imageUrl: null
});
```

#### remove_split

Remove a split.

```javascript
await Tauri.invoke('remove_split', { index: 5 });
```

#### rename_split

Rename a split.

```javascript
await Tauri.invoke('rename_split', {
  index: 5,
  name: 'Renamed Boss'
});
```

#### reorder_splits

Move a split to new position.

```javascript
await Tauri.invoke('reorder_splits', {
  fromIndex: 3,
  toIndex: 5
});
```

#### set_split_image

Set image for a split.

```javascript
await Tauri.invoke('set_split_image', {
  index: 5,
  imagePath: 'C:/images/boss.png'
});
```

### Timer Commands

#### start_timer

Start the timer.

```javascript
await Tauri.invoke('start_timer');
```

#### pause_timer

Pause the timer.

```javascript
await Tauri.invoke('pause_timer');
```

#### reset_timer

Reset the timer.

```javascript
await Tauri.invoke('reset_timer');
```

#### get_timer_state

Get current timer state.

```javascript
const timer = await Tauri.invoke('get_timer_state');
```

**Returns:**
```json
{
  "elapsed": 754567,
  "state": "running",
  "formatted": "12:34.567"
}
```

### Settings Commands

#### get_settings

Get all settings.

```javascript
const settings = await Tauri.invoke('get_settings');
```

#### update_settings

Update settings.

```javascript
await Tauri.invoke('update_settings', {
  settings: {
    theme: 'dark',
    language: 'en'
  }
});
```

#### get_hotkeys

Get hotkey configuration.

```javascript
const hotkeys = await Tauri.invoke('get_hotkeys');
```

#### set_hotkey

Set a hotkey.

```javascript
await Tauri.invoke('set_hotkey', {
  action: 'add_hit',
  key: 'NumpadAdd'
});
```

### Statistics Commands

#### get_game_statistics

Get statistics for a game.

```javascript
const stats = await Tauri.invoke('get_game_statistics', {
  gameId: 'dark-souls-3'
});
```

**Returns:**
```json
{
  "attempts": 150,
  "completions": 45,
  "completionRate": 0.3,
  "personalBest": 32,
  "averageHits": 48.5,
  "totalPlaytime": 3600000,
  "lastPlayed": "2024-01-15T10:30:00Z"
}
```

#### get_split_statistics

Get statistics for a specific split.

```javascript
const stats = await Tauri.invoke('get_split_statistics', {
  gameId: 'dark-souls-3',
  splitId: 'vordt'
});
```

### Autosplitter Commands

#### start_autosplitter

Start the autosplitter.

```javascript
await Tauri.invoke('start_autosplitter');
```

#### stop_autosplitter

Stop the autosplitter.

```javascript
await Tauri.invoke('stop_autosplitter');
```

#### get_autosplitter_status

Get autosplitter status.

```javascript
const status = await Tauri.invoke('get_autosplitter_status');
```

**Returns:**
```json
{
  "running": true,
  "attached": true,
  "processName": "DarkSoulsIII.exe",
  "lastScan": "2024-01-15T10:30:00Z"
}
```

### Plugin SDK Commands

#### get_sdk_plugins

Get all SDK plugins.

```javascript
const plugins = await Tauri.invoke('get_sdk_plugins');
```

**Returns:**
```json
[
  {
    "id": "note-tracker",
    "name": "Note Tracker",
    "version": "1.0.0",
    "author": "Developer",
    "hasNative": false,
    "hasUI": true
  }
]
```

#### get_sdk_plugin_manifest

Get full plugin manifest.

```javascript
const manifest = await Tauri.invoke('get_sdk_plugin_manifest', {
  pluginId: 'note-tracker'
});
```

#### initialize_sdk_plugin

Initialize a plugin.

```javascript
await Tauri.invoke('initialize_sdk_plugin', {
  pluginId: 'note-tracker'
});
```

#### initialize_all_sdk_plugins

Initialize all plugins.

```javascript
await Tauri.invoke('initialize_all_sdk_plugins');
```

#### invoke_sdk_plugin_command

Invoke a plugin command.

```javascript
const result = await Tauri.invoke('invoke_sdk_plugin_command', {
  pluginId: 'note-tracker',
  command: 'getData',
  args: '{}'
});
```

#### sdk_read_state

Read state through plugin SDK.

```javascript
const value = await Tauri.invoke('sdk_read_state', {
  pluginId: 'note-tracker',
  path: 'current_run.splits'
});
```

#### sdk_write_state

Write state through plugin SDK.

```javascript
await Tauri.invoke('sdk_write_state', {
  pluginId: 'note-tracker',
  path: 'plugins.note-tracker.data',
  value: '{"key": "value"}'
});
```

#### sdk_emit_event

Emit event from plugin.

```javascript
await Tauri.invoke('sdk_emit_event', {
  pluginId: 'note-tracker',
  eventType: 'note-tracker:saved',
  payload: '{"note": "test"}'
});
```

#### get_sdk_plugins_dir

Get plugins directory path.

```javascript
const dir = await Tauri.invoke('get_sdk_plugins_dir');
```

#### rediscover_sdk_plugins

Rescan plugins directory.

```javascript
await Tauri.invoke('rediscover_sdk_plugins');
```

### OBS Commands

#### start_obs_server

Start the OBS HTTP server.

```javascript
await Tauri.invoke('start_obs_server', { port: 8085 });
```

#### stop_obs_server

Stop the OBS HTTP server.

```javascript
await Tauri.invoke('stop_obs_server');
```

#### get_obs_status

Get OBS server status.

```javascript
const status = await Tauri.invoke('get_obs_status');
```

### Multi-Run Commands

#### create_multirun

Create a new multi-run.

```javascript
await Tauri.invoke('create_multirun', {
  name: 'Soulsborne Marathon',
  games: ['dark-souls-3', 'sekiro', 'elden-ring']
});
```

#### start_multirun

Start a multi-run.

```javascript
await Tauri.invoke('start_multirun', { multirunId: 'marathon-1' });
```

#### next_game

Advance to next game in multi-run.

```javascript
await Tauri.invoke('next_game');
```

#### previous_game

Go back to previous game in multi-run.

```javascript
await Tauri.invoke('previous_game');
```

---

## Plugin SDK API

See [[Plugin SDK]] for complete documentation.

### PluginHost Methods

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `readState(path)` | path: string | Promise<any> | Read app state |
| `writeState(path, value)` | path: string, value: any | Promise<void> | Write app state |
| `subscribe(event, handler)` | event: string, handler: fn | unsubscribe fn | Subscribe to events |
| `emit(event, payload)` | event: string, payload: any | Promise<void> | Emit event |
| `invokeCommand(plugin, cmd, args)` | plugin: string, cmd: string, args: any | Promise<any> | Call plugin command |
| `debug(msg)` | msg: string | void | Log debug |
| `info(msg)` | msg: string | void | Log info |
| `warn(msg)` | msg: string | void | Log warning |
| `error(msg)` | msg: string | void | Log error |
| `destroy()` | - | void | Cleanup |

### PluginManager Methods

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `getPlugins()` | - | Promise<Plugin[]> | Get all plugins |
| `getManifest(id)` | id: string | Promise<Manifest> | Get plugin manifest |
| `getPluginsDir()` | - | Promise<string> | Get plugins directory |
| `initializePlugin(id)` | id: string | Promise<void> | Initialize plugin |
| `initializeAll()` | - | Promise<void> | Initialize all |
| `loadComponent(id, path, el)` | id: string, path: string, el: Element | Promise<void> | Load UI |
| `getViews()` | - | View[] | Get registered views |
| `getWidgetsForTarget(target)` | target: string | Widget[] | Get widgets |

---

## Event Reference

### Frontend Events

| Event | Payload | Description |
|-------|---------|-------------|
| `state:changed` | `{ path, value }` | State changed |
| `splits:changed` | `{ splits }` | Splits modified |
| `games:changed` | `{ games }` | Games list changed |
| `multirun:changed` | `{ multirun }` | Multi-run changed |
| `timer:tick` | `{ elapsed, formatted }` | Timer tick |
| `hit:added` | `{ count, total }` | Hit added |
| `split:completed` | `{ index, name }` | Split completed |
| `run:reset` | `{}` | Run reset |
| `preset:loaded` | `{ presetId }` | Preset loaded |

### Backend Events

| Event | Payload | Description |
|-------|---------|-------------|
| `hit_added` | `{ count, total, split_index }` | Hit added |
| `hit_undone` | `{ count, total, split_index }` | Hit undone |
| `split_completed` | `{ index, name, hits, time }` | Split done |
| `run_reset` | `{}` | Run reset |
| `timer_started` | `{ time }` | Timer started |
| `timer_stopped` | `{ time }` | Timer stopped |
| `game_selected` | `{ game_id }` | Game selected |
| `splits_changed` | `{ splits }` | Splits changed |

---

## Error Handling

### HTTP Errors

| Code | Meaning |
|------|---------|
| 200 | Success |
| 400 | Bad request - invalid parameters |
| 404 | Not found - endpoint doesn't exist |
| 500 | Internal server error |

### Tauri Errors

Commands throw on failure:

```javascript
try {
  await Tauri.invoke('select_game', { gameId: 'invalid' });
} catch (error) {
  console.error('Failed:', error);
  // error.message contains details
}
```

### Plugin Errors

```javascript
try {
  await host.invokeCommand('other-plugin', 'command', {});
} catch (error) {
  if (error.type === 'PermissionDenied') {
    // Handle permission error
  } else if (error.type === 'CommandNotFound') {
    // Handle missing command
  }
}
```

---

## Rate Limits

### HTTP API

- 100 requests/second
- 1000 requests/minute
- No authentication required (localhost only)

### WebSocket

- 50 messages/second
- Automatic reconnection supported
- Heartbeat every 30 seconds

### Plugin API

- No explicit limits
- Permission checks may limit access
- State writes throttled to prevent spam

---

## Security

### Local Only

All APIs are localhost-only by default:
- HTTP: `127.0.0.1:8085`
- WebSocket: `127.0.0.1:8085`
- No remote access without configuration

### Plugin Sandboxing

Plugins are sandboxed:
- Filesystem access requires permission
- Network access requires permission
- State access is path-restricted
- Commands must be whitelisted
- Events are permission-checked

### No Authentication

Currently no authentication for local APIs.
Future versions may add optional auth for remote access.
