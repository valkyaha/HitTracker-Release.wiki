# Twitch Integration

NYA Core integrates with Twitch for chat commands and channel point redemptions.

## Setup

### Connecting Your Account

1. Go to Settings > Twitch
2. Click "Connect with Twitch"
3. Authorize NYA Core in browser
4. Return to app - connected!

## Chat Commands

### Default Commands

| Command | Response |
|---------|----------|
| `!hits` | Current hit count |
| `!pb` | Personal best |
| `!split` | Current split name |
| `!timer` | Current run time |
| `!boss` | Current boss name |
| `!total` | Total hits this run |
| `!delta` | Comparison to PB |

### Customizing Commands

1. Settings > Twitch > Commands
2. Click command to edit
3. Modify response template
4. Save changes

### Response Variables

| Variable | Value |
|----------|-------|
| `{hits}` | Current split hits |
| `{total}` | Total run hits |
| `{pb}` | Personal best |
| `{delta}` | PB comparison |
| `{split}` | Current split name |
| `{timer}` | Current time |
| `{game}` | Game name |

Example:
```
!hits response: "{split}: {hits} hits ({delta} vs PB)"
Output: "Vordt: 3 hits (+1 vs PB)"
```

### Custom Commands

1. Settings > Twitch > Custom Commands
2. Click "Add Command"
3. Enter trigger (e.g., `!stats`)
4. Enter response template
5. Set cooldown (optional)

## Channel Points

### Available Actions

| Action | Effect |
|--------|--------|
| Add Hit | Increases hit counter |
| Remove Hit | Decreases hit counter |
| Show Stats | Posts stats to chat |

### Setting Up Redemptions

1. Settings > Twitch > Channel Points
2. Click "Create Redemption"
3. Configure title, cost, action
4. Enable on Twitch

## Event Notifications

### Chat Announcements

Auto-announce:
- New PB achieved
- Run completed
- Gold splits

### Configuration

1. Settings > Twitch > Announcements
2. Toggle events to announce
3. Customize messages

## Permissions

Configure who can use commands:
- Broadcaster only
- Moderators
- VIPs
- Subscribers
- Everyone

## Moderator Commands

Additional commands for mods:
- `!reset` - Reset current run
- `!sethits X` - Set hit count

## Troubleshooting

### Connection Issues

1. Check internet connection
2. Revoke and re-authorize
3. Verify Twitch is online

### Commands Not Working

1. Check command is enabled
2. Verify bot has permissions
3. Check cooldown status

### Disconnecting

1. Settings > Twitch > Disconnect
2. Revoke on Twitch: Settings > Connections
