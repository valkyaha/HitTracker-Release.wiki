# Installation

## Download Options

### Installer (Recommended)

1. Download the latest `.msi` installer from [Releases](https://github.com/valkyaha/HitTracker-Release/releases)
2. Run the installer
3. Follow the setup wizard
4. Launch NYA Core from Start Menu

### Portable Version

1. Download the `.zip` portable archive from Releases
2. Extract to your preferred location
3. Run `NYA Core.exe`

The portable version includes:
- Pre-bundled plugins
- Language files
- All dependencies

## First Launch

On first launch, NYA Core will:
1. Create configuration directory at `%APPDATA%/NYA Core`
2. Download latest game plugins
3. Download language files
4. Initialize default settings

### Configuration Folder

```
%APPDATA%/NYA Core/
├── config.json           # Application settings
├── games/                # Saved game data
├── plugins/              # Downloaded game plugins
├── languages/            # Translation files
├── themes/               # Custom OBS themes
└── logs/                 # Application logs
```

## Updating

### Auto-Update

NYA Core checks for updates on startup:
1. If update available, notification appears
2. Click "Update Now" to download
3. App restarts automatically

### Manual Update

1. Download latest version from Releases
2. Close NYA Core
3. Run new installer or replace portable folder

## Troubleshooting

### App Won't Start

1. **Missing Visual C++ Runtime**
   - Download from Microsoft
   - Install both x64 and x86 versions

2. **Antivirus Blocking**
   - Add exception for NYA Core
   - Memory reading may trigger false positives

3. **Windows Defender SmartScreen**
   - Click "More info"
   - Click "Run anyway"

### Configuration Reset

To reset to defaults:
1. Close NYA Core
2. Delete `%APPDATA%/NYA Core/config.json`
3. Restart application

## Uninstallation

### Installer Version

1. Open Windows Settings > Apps
2. Find "NYA Core"
3. Click Uninstall

### Complete Removal

To remove all data:
1. Uninstall the application
2. Delete `%APPDATA%/NYA Core`
