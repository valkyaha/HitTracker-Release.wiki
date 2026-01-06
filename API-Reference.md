# API Reference

NYA Core provides APIs for integration and customization.

## HTTP API

Base URL: `http://localhost:8085`

### GET /api/state

Returns complete application state.

```json
{
  "currentSplitIndex": 2,
  "currentSplitName": "Vordt",
  "currentSplitHits": 3,
  "totalHits": 15,
  "timer": "12:34.567",
  "timerState": "running",
  "status": "active",
  "splits": [...],
  "gameName": "Dark Souls III",
  "presetName": "All Bosses",
  "pbTotalHits": 45,
  "pbDelta": "+3",
  "aheadBehind": "behind",
  "practiceMode": false
}
```

### GET /api/splits

Returns split list with details.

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
      "current": false
    }
  ]
}
```

### GET /api/timer

Returns timer state.

```json
{
  "elapsed": 754567,
  "formatted": "12:34.567",
  "state": "running"
}
```

### POST /api/action

Trigger actions remotely.

```json
{
  "action": "hit",
  "value": 1
}
```

| Action | Description |
|--------|-------------|
| `hit` | Add/remove hits |
| `split` | Complete split |
| `reset` | Reset run |
| `timer_start` | Start timer |
| `timer_pause` | Pause timer |

## WebSocket

Real-time updates: `ws://localhost:8085/ws`

### Events

```json
{
  "type": "state_update",
  "data": { ... }
}
```

Types:
- `state_update` - Full state changed
- `hit` - Hit count changed
- `split` - Split changed
- `timer` - Timer state changed
- `reset` - Run reset

## Plugin API

### PluginHost Methods

#### getState()
```javascript
const state = await pluginHost.getState();
```

#### onEvent(event, callback)
```javascript
pluginHost.onEvent('hit', (data) => {
  console.log(data.count);
});
```

#### sendEvent(event, data)
```javascript
pluginHost.sendEvent('my_event', { key: 'value' });
```

#### getStorage(key)
```javascript
const value = await pluginHost.getStorage('key');
```

#### setStorage(key, value)
```javascript
await pluginHost.setStorage('key', 'value');
```

#### callCommand(command, args)
```javascript
await pluginHost.callCommand('add_hit', { count: 1 });
```

### Available Events

| Event | Data |
|-------|------|
| `hit` | `{ count, total }` |
| `split` | `{ index, name }` |
| `reset` | `{}` |
| `timer_start` | `{ time }` |
| `timer_pause` | `{ time }` |
| `game_selected` | `{ gameId }` |
| `state_update` | `{ state }` |

## Tauri Commands

Internal frontend commands:

### Counter
- `get_current_state`
- `add_hit { count }`
- `undo_hit { count }`
- `split`
- `previous_split`
- `reset_run`

### Game
- `list_games`
- `select_game { gameId }`
- `select_preset { presetId }`
- `get_game_details { gameId }`

### Timer
- `start_timer`
- `pause_timer`
- `reset_timer`
- `get_timer_state`

### Settings
- `get_settings`
- `update_settings { settings }`

## Error Handling

### HTTP Errors

| Code | Meaning |
|------|---------|
| 200 | Success |
| 400 | Bad request |
| 404 | Not found |
| 500 | Internal error |

### JavaScript Errors

```javascript
try {
  await pluginHost.callCommand('invalid');
} catch (error) {
  console.error('Failed:', error);
}
```

## Rate Limits

- HTTP: 100 requests/second
- WebSocket: 50 messages/second
