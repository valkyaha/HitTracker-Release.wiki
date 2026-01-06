# OBS Integration

NYA Core provides streaming overlays through a built-in HTTP server.

## Quick Start

1. Start the OBS server from Settings > OBS
2. Copy the overlay URL (e.g., `http://localhost:8085/overlay/counter`)
3. Add a Browser Source in OBS
4. Paste the URL and set dimensions
5. Customize appearance in NYA Core

## Available Overlays

| Overlay | URL | Description |
|---------|-----|-------------|
| Counter | `/overlay/counter` | Current split hits, total hits, timer |
| Splits | `/overlay/splits` | Boss checklist with hits and status |
| Progress | `/overlay/progress` | Visual completion bar |
| Game Tabs | `/overlay/tabs` | Multi-run game selector |
| Status | `/overlay/status` | Game and preset name |
| Composite | `/overlay/composite` | All-in-one customizable layout |
| Preview | `/overlay/preview` | All overlays for testing |

## Server Configuration

### Default Settings
- **Port:** 8085 (configurable)
- **Update Rate:** 100ms
- **Address:** `http://localhost:8085`

### Changing the Port

1. Go to Settings > OBS
2. Enter a new port number
3. Restart the OBS server
4. Update your OBS browser sources

## OBS Browser Source Setup

### Recommended Settings

| Setting | Value |
|---------|-------|
| Width | 400-800px |
| Height | Varies by overlay |
| FPS | 30 |
| Shutdown when not visible | Disabled |
| Refresh when scene active | Enabled |

### Example Dimensions

| Overlay | Size |
|---------|------|
| Counter | 400x150 |
| Splits | 300x600 |
| Progress | 400x30 |
| Status | 300x60 |
| Composite | 1920x1080 |

## Customization

### Counter Overlay Options
- Background color and opacity
- Text color and font
- Timer format
- Show/hide total hits
- Show/hide PB delta

### Splits Overlay Options
- Layout (vertical/horizontal)
- Show/hide boss images
- Max visible splits
- Current split highlight

See [[CSS Customization]] for advanced styling.

## Data API

JSON data available at `/api/state`:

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
  "pbTotalHits": 45,
  "pbDelta": "+3"
}
```

## Theme Presets

Save and load themes:
1. Customize your overlay
2. Click "Save Theme"
3. Load saved themes from dropdown

## Troubleshooting

### Overlay Not Loading

1. Check if OBS server is running
2. Verify the port is not in use
3. Try refreshing the browser source
4. Check firewall settings

### Data Not Updating

1. Ensure NYA Core is running
2. Check browser source "Refresh" setting
3. Verify WebSocket connection
