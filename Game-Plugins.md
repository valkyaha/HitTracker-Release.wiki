# Game Plugins

Game plugins define support for specific games using TOML configuration files. They provide boss definitions, speedrun presets, and autosplitter memory configurations.

---

## Plugin Architecture

NYA Core uses a modular plugin system that supports:
- **Inline Configuration** - All data in a single `plugin.toml`
- **Modular Files** - Separate files for bosses, presets, autosplitter, etc.
- **Mixed Approach** - Main manifest with optional modular overrides

---

## Folder Structure

### Full Modular Structure

```
plugins/
└── dark-souls-3/
    ├── plugin.toml           # Main manifest (required)
    ├── bosses.toml           # Boss definitions
    ├── presets.toml          # Run category presets
    ├── autosplitter.toml     # Memory patterns & config
    ├── checkpoints.toml      # Bonfires/sites of grace
    ├── flags.toml            # Event flags (NPCs, items, etc.)
    ├── tools.toml            # Recommended tools
    └── templates/            # Images and assets
        ├── game-icon.png
        └── boss-images/
            ├── iudex_gundyr.png
            └── vordt.png
```

### Minimal Structure

```
plugins/
└── my-game/
    └── plugin.toml           # Everything inline
```

---

## Modular Files Reference

| File | Content | Purpose |
|------|---------|---------|
| `plugin.toml` | `[plugin]`, `[process]`, etc. | Main manifest (required) |
| `bosses.toml` | `[[bosses]]` array | Boss/split definitions |
| `presets.toml` | `[[presets]]` array | Speedrun category presets |
| `autosplitter.toml` | `[autosplitter]` table | Memory patterns & algorithms |
| `checkpoints.toml` | `[[checkpoints]]` array | Save points (bonfires, lamps) |
| `flags.toml` | `[[known_flags]]` array | Event flags (covenants, doors) |
| `tools.toml` | `[[tools]]` array | Recommended third-party tools |

When modular files exist, their content is **merged** with the main manifest.

---

## Main Manifest (plugin.toml)

### Complete Reference

```toml
#═══════════════════════════════════════════════════════════════
# PLUGIN METADATA (Required)
#═══════════════════════════════════════════════════════════════

[plugin]
id = "dark-souls-3"              # Unique identifier (lowercase, hyphens)
name = "Dark Souls III"          # Display name
short_name = "DS3"               # Abbreviation for compact UI
version = "2.0.0"                # Plugin version
author = "NYA Core Team"         # Author name
description = "Full support for Dark Souls III including all DLC"
image = "templates/game-icon.png"  # Game thumbnail
update_url = "https://github.com/valkyaha/NYA-Core-Assets/..."

#═══════════════════════════════════════════════════════════════
# PROCESS DETECTION
#═══════════════════════════════════════════════════════════════

[process]
names = ["DarkSoulsIII.exe", "darksoulsiii.exe"]

#═══════════════════════════════════════════════════════════════
# SAVE FILE LOCATION
#═══════════════════════════════════════════════════════════════

save_location_windows = "%APPDATA%/DarkSoulsIII"
save_location_linux = "~/.local/share/Steam/userdata"
save_type = "folder"             # "folder" or "file"

#═══════════════════════════════════════════════════════════════
# AUTOSPLITTER CONFIGURATION
#═══════════════════════════════════════════════════════════════

[autosplitter]
enabled = true
algorithm = "category_decomposition"

# Algorithm-specific config (see Autosplitter section below)
[autosplitter.category_config]
primary_pattern = "event_flag_man"
base_offset = 0x218
entry_size = 0x18
category_count = 6
category_multiplier = 0xa8

# Memory patterns
[[autosplitter.patterns]]
name = "event_flag_man"
pattern = "48 8B 0D ?? ?? ?? ?? 48 85 C9 74 ?? 41 B8"
rip_offset = 3
instruction_len = 7

[[autosplitter.patterns]]
name = "game_data_man"
pattern = "48 8B 05 ?? ?? ?? ?? 48 85 C0 74 0F 48 39 88"
rip_offset = 3
instruction_len = 7
fallback_patterns = [
    "48 8B 1D ?? ?? ?? ?? 48 85 DB 74 ?? 8B 8B"
]

# Derived pointers
[autosplitter.pointers]
player_game_data = { base = "game_data_man", offsets = [0, 0x10] }
player_position = { base = "player_ins", offsets = [0, 0x68, 0x68, 0x28, 0x10] }

#═══════════════════════════════════════════════════════════════
# BOSSES (Can be in bosses.toml)
#═══════════════════════════════════════════════════════════════

[[bosses]]
id = "iudex_gundyr"
name = "Iudex Gundyr"
location = "Cemetery of Ash"
required = true
is_dlc = false
flag_id = 14000800
order = 1
image = "templates/boss-images/iudex_gundyr.png"
aliases = ["Gundyr", "Tutorial Boss"]

[[bosses]]
id = "vordt"
name = "Vordt of the Boreal Valley"
location = "High Wall of Lothric"
required = true
is_dlc = false
flag_id = 13100800
order = 2

# DLC Boss example
[[bosses]]
id = "sister_friede"
name = "Sister Friede"
location = "Ariandel Chapel"
required = false
is_dlc = true
dlc_name = "Ashes of Ariandel"
flag_id = 45000800
order = 20

#═══════════════════════════════════════════════════════════════
# PRESETS (Can be in presets.toml)
#═══════════════════════════════════════════════════════════════

[[presets]]
id = "any-percent"
name = "Any%"
description = "Required bosses only (13 bosses)"
boss_ids = [
    "iudex_gundyr", "vordt", "crystal_sage", "deacons",
    "abyss_watchers", "high_lord_wolnir", "pontiff", "yhorm",
    "aldrich", "dancer", "dragonslayer_armour", "twin_princes",
    "soul_of_cinder"
]

[[presets]]
id = "all-bosses"
name = "All Bosses"
description = "All main game bosses (19 bosses)"
include_required = true
include_optional = true
include_dlc = false

[[presets]]
id = "all-bosses-dlc"
name = "All Bosses + DLC"
description = "All bosses including DLC (25 bosses)"
include_required = true
include_optional = true
include_dlc = true

#═══════════════════════════════════════════════════════════════
# CHECKPOINTS (Can be in checkpoints.toml)
#═══════════════════════════════════════════════════════════════

[[checkpoints]]
id = "firelink_shrine"
name = "Firelink Shrine"
location = "Firelink Shrine"
flag_id = 14000000
checkpoint_type = "bonfire"

[[checkpoints]]
id = "high_wall"
name = "High Wall of Lothric"
location = "High Wall of Lothric"
flag_id = 13100000
checkpoint_type = "bonfire"

#═══════════════════════════════════════════════════════════════
# KNOWN FLAGS (Can be in flags.toml)
#═══════════════════════════════════════════════════════════════

[[known_flags]]
id = "covenant_way_of_blue"
name = "Covenant: Way of Blue"
category = "covenants"
flag_id = 13000100

[[known_flags]]
id = "estus_shard_high_wall"
name = "Estus Shard (High Wall)"
category = "items"
flag_id = 13100510

[[known_flags]]
id = "npc_greirat_freed"
name = "Greirat Freed"
category = "npcs"
flag_id = 13900200

#═══════════════════════════════════════════════════════════════
# TOOLS (Can be in tools.toml)
#═══════════════════════════════════════════════════════════════

[[tools]]
name = "DS3 Practice Tool"
description = "Teleport, god mode, and more"
author = "Jerem584"
version = "2.1.0"
download_url = "https://github.com/Jerem584/ds3-practice-tool"
category = "practice"
required = false

[[tools]]
name = "DS3 Connection Manager"
description = "Control online connections"
author = "TechtonicaDS3"
version = "1.0.1"
download_url = "https://..."
category = "utility"
required = false
```

---

## Modular Files

### bosses.toml

```toml
# Boss definitions for the game

[[bosses]]
id = "iudex_gundyr"
name = "Iudex Gundyr"
location = "Cemetery of Ash"
required = true                   # Required for All Bosses preset
is_dlc = false
flag_id = 14000800               # Memory flag ID
order = 1                        # Display order
image = "templates/bosses/iudex_gundyr.png"
aliases = ["Gundyr", "Tutorial Boss"]

[[bosses]]
id = "vordt"
name = "Vordt of the Boreal Valley"
location = "High Wall of Lothric"
required = true
is_dlc = false
flag_id = 13100800
order = 2

[[bosses]]
id = "curse_rotted_greatwood"
name = "Curse-Rotted Greatwood"
location = "Undead Settlement"
required = false                  # Optional boss
is_dlc = false
flag_id = 13000800
order = 3

# DLC Boss
[[bosses]]
id = "champion_gravetender"
name = "Champion's Gravetender"
location = "Depths of the Painting"
required = false
is_dlc = true
dlc_name = "Ashes of Ariandel"
flag_id = 45100800
order = 21
```

### Boss Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique identifier |
| `name` | string | Yes | Display name |
| `location` | string | No | Area name |
| `required` | bool | No | Include in "All Bosses" |
| `is_dlc` | bool | No | DLC content |
| `dlc_name` | string | No | DLC name if applicable |
| `flag_id` | int | Yes* | Memory flag ID (*for autosplitter) |
| `order` | int | No | Display order |
| `image` | string | No | Path to image |
| `aliases` | array | No | Alternative names |

---

### presets.toml

```toml
# Speedrun category presets

[[presets]]
id = "any-percent"
name = "Any%"
description = "Beat the game as fast as possible"
boss_ids = [
    "iudex_gundyr",
    "vordt",
    "dancer",
    "dragonslayer_armour",
    "twin_princes",
    "soul_of_cinder"
]

[[presets]]
id = "all-bosses"
name = "All Bosses"
description = "Defeat all main game bosses"
include_required = true
include_optional = true
include_dlc = false

[[presets]]
id = "all-bosses-dlc"
name = "All Bosses + DLC"
description = "Defeat all bosses including DLC"
include_required = true
include_optional = true
include_dlc = true

[[presets]]
id = "custom-route"
name = "Custom Route"
description = "Specific boss order"
boss_ids = [
    "iudex_gundyr",
    "vordt",
    # Custom ordering...
]
```

### Preset Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `name` | string | Display name |
| `description` | string | Category description |
| `boss_ids` | array | Explicit boss list |
| `include_required` | bool | Include `required=true` bosses |
| `include_optional` | bool | Include `required=false` bosses |
| `include_dlc` | bool | Include DLC bosses |

---

### autosplitter.toml

```toml
# Autosplitter memory configuration

[autosplitter]
enabled = true
algorithm = "category_decomposition"

#═══════════════════════════════════════════════════════════════
# ALGORITHM CONFIG
#═══════════════════════════════════════════════════════════════

# For DS3, Sekiro (Category Decomposition)
[autosplitter.category_config]
primary_pattern = "event_flag_man"
secondary_pattern = "field_area"
base_offset = 0x218              # 536 decimal
entry_size = 0x18                # 24 decimal
category_count = 6
category_multiplier = 0xa8       # 168 decimal

# For Elden Ring, AC6 (Binary Tree)
# [autosplitter.tree_config]
# pattern = "event_flag_man"
# divisor = 10000
# left_offset = 0x8
# right_offset = 0x10
# data_offset = 0x18

# For DS1 Remastered (Offset Table)
# [autosplitter.offset_table_config]
# base_pattern = "event_flags"
# group_offset = 0
# area_offset = 0x4
# section_offset = 0x8

# For DS2 SOTFS (Kill Counter)
# [autosplitter.kill_counter_config]
# base_pattern = "boss_kills"
# counter_offset = 0x8

#═══════════════════════════════════════════════════════════════
# MEMORY PATTERNS
#═══════════════════════════════════════════════════════════════

[[autosplitter.patterns]]
name = "event_flag_man"
pattern = "48 8B 0D ?? ?? ?? ?? 48 85 C9 74 ?? 41 B8 ?? ?? ?? ?? E8"
rip_offset = 3                   # Offset to RIP-relative address
instruction_len = 7              # Total instruction length
# Optional fallback patterns for different game versions
fallback_patterns = [
    "48 8B 0D ?? ?? ?? ?? 48 85 C9 74 ?? E8"
]

[[autosplitter.patterns]]
name = "game_data_man"
pattern = "48 8B 05 ?? ?? ?? ?? 48 85 C0 74 0F 48 39 88"
rip_offset = 3
instruction_len = 7

[[autosplitter.patterns]]
name = "player_ins"
pattern = "48 8B 0D ?? ?? ?? ?? 48 85 C9 74 09 48 8B 49 68"
rip_offset = 3
instruction_len = 7

#═══════════════════════════════════════════════════════════════
# POINTER CHAINS
#═══════════════════════════════════════════════════════════════

# Named pointer chains for common data
[[autosplitter.pointer_chains]]
name = "player_hp"
offsets = [0, 0x68, 0xD8]

[[autosplitter.pointer_chains]]
name = "player_position"
offsets = [0, 0x68, 0x68, 0x28, 0x10]

#═══════════════════════════════════════════════════════════════
# DERIVED POINTERS
#═══════════════════════════════════════════════════════════════

# Pointers derived from pattern bases
[autosplitter.pointers]
player_game_data = { base = "game_data_man", offsets = [0, 0x10] }
player_stats = { base = "game_data_man", offsets = [0, 0x10, 0x48] }
world_flags = { base = "event_flag_man", offsets = [0] }

#═══════════════════════════════════════════════════════════════
# MEMORY LAYOUT (Advanced)
#═══════════════════════════════════════════════════════════════

[autosplitter.memory_layout]
flag_divisor_primary = 10000000
flag_divisor_secondary = 1000
flag_bit_mask = 0xFFFFFFFF
```

### Pattern Syntax

Patterns use hex bytes with wildcards:
- `48 8B 0D` - Literal bytes
- `??` - Wildcard (any byte)
- `? ?` - Alternative wildcard syntax

---

### checkpoints.toml

```toml
# Checkpoints (bonfires, lamps, sites of grace, etc.)

[[checkpoints]]
id = "firelink_shrine"
name = "Firelink Shrine"
location = "Firelink Shrine"
flag_id = 14000000
checkpoint_type = "bonfire"
order = 1

[[checkpoints]]
id = "high_wall_of_lothric"
name = "High Wall of Lothric"
location = "High Wall of Lothric"
flag_id = 13100000
checkpoint_type = "bonfire"
order = 2

[[checkpoints]]
id = "tower_on_the_wall"
name = "Tower on the Wall"
location = "High Wall of Lothric"
flag_id = 13100100
checkpoint_type = "bonfire"
order = 3
```

### Checkpoint Types

| Type | Games |
|------|-------|
| `bonfire` | Dark Souls series |
| `lantern` | Bloodborne |
| `sculptor_idol` | Sekiro |
| `site_of_grace` | Elden Ring |
| `checkpoint` | Generic |

---

### flags.toml

```toml
# Known event flags for tracking

[[known_flags]]
id = "covenant_way_of_blue"
name = "Covenant: Way of Blue Joined"
category = "covenants"
flag_id = 13000100

[[known_flags]]
id = "covenant_sunbros"
name = "Covenant: Warriors of Sunlight Joined"
category = "covenants"
flag_id = 13000110

[[known_flags]]
id = "estus_shard_high_wall"
name = "Estus Shard (High Wall)"
category = "items"
flag_id = 13100510
location = "High Wall of Lothric"

[[known_flags]]
id = "undead_bone_shard_undead_settlement"
name = "Undead Bone Shard (Undead Settlement)"
category = "items"
flag_id = 13200510
location = "Undead Settlement"

[[known_flags]]
id = "npc_greirat_freed"
name = "Greirat Freed from Cell"
category = "npcs"
flag_id = 13900200

[[known_flags]]
id = "door_high_wall_shortcut"
name = "High Wall Shortcut Door Opened"
category = "doors"
flag_id = 13100300
```

### Flag Categories

| Category | Description |
|----------|-------------|
| `covenants` | Covenant membership |
| `items` | Key items, shards |
| `npcs` | NPC quest progress |
| `doors` | Shortcuts, locked doors |
| `events` | Story events |
| `bonfires` | Bonfire unlocks |

---

### tools.toml

```toml
# Recommended tools for this game

[[tools]]
name = "DS3 Practice Tool"
description = "Teleport, no damage, item spawning, and more"
author = "Jerem584"
version = "2.1.0"
download_url = "https://github.com/Jerem584/ds3-practice-tool/releases"
category = "practice"
required = false

[[tools]]
name = "DS3 Save Manager"
description = "Backup and restore save files"
author = "Jerem584"
version = "1.5.0"
download_url = "https://github.com/..."
category = "saves"
required = false

[[tools]]
name = "Gadget"
description = "Memory viewer and editor"
author = "inuNorii"
version = "4.0.0"
download_url = "https://github.com/..."
category = "debug"
required = false
```

### Tool Categories

| Category | Description |
|----------|-------------|
| `practice` | Practice tools |
| `saves` | Save management |
| `debug` | Debug/memory tools |
| `utility` | General utilities |
| `streaming` | OBS/streaming tools |

---

## Autosplitter Algorithms

### Category Decomposition (DS3, Sekiro)

Flags stored in categorized memory blocks.

```toml
[autosplitter]
algorithm = "category_decomposition"

[autosplitter.category_config]
primary_pattern = "event_flag_man"
base_offset = 0x218
entry_size = 0x18
category_count = 6
category_multiplier = 0xa8
```

**How it works:**
```
Flag ID: 14000800
├── Category = 14000800 / 10000000 = 1
├── Subcategory = (14000800 % 10000000) / 1000 = 4000
└── Bit index = 14000800 % 1000 = 800
```

### Binary Tree (Elden Ring, AC6)

Flags stored in tree structure.

```toml
[autosplitter]
algorithm = "binary_tree"

[autosplitter.tree_config]
pattern = "event_flag_man"
divisor = 10000
left_offset = 0x8
right_offset = 0x10
data_offset = 0x18
```

**How it works:**
```
Flag ID: 10000800
├── Category = 10000800 / 10000 = 1000
└── Bit = 10000800 % 10000 = 800

Tree traversal to find category node.
```

### Offset Table (DS1 Remastered)

Direct offset lookup.

```toml
[autosplitter]
algorithm = "offset_table"

[autosplitter.offset_table_config]
base_pattern = "event_flags"
group_offset = 0
area_offset = 0x4
section_offset = 0x8
```

### Kill Counter (DS2 SOTFS)

Kill count tracking.

```toml
[autosplitter]
algorithm = "kill_counter"

[autosplitter.kill_counter_config]
base_pattern = "boss_kills"
counter_offset = 0x8
```

**How it works:**
```
Flag ID = byte offset in counter array
Boss dead if counter > 0
```

---

## Complete Example: Dark Souls III

### Folder Structure

```
plugins/dark-souls-3/
├── plugin.toml              # Main manifest
├── bosses.toml              # 25 bosses (main + DLC)
├── presets.toml             # 4 presets
├── autosplitter.toml        # Memory config
├── checkpoints.toml         # 77 bonfires
├── flags.toml               # 100+ known flags
├── tools.toml               # 4 recommended tools
└── templates/
    ├── game-icon.png
    └── bosses/
        ├── iudex_gundyr.png
        ├── vordt.png
        └── ...
```

### plugin.toml (Main Manifest)

```toml
[plugin]
id = "dark-souls-3"
name = "Dark Souls III"
short_name = "DS3"
version = "2.0.0"
author = "NYA Core Team"
description = "Complete Dark Souls III support with autosplitter"
image = "templates/game-icon.png"

[process]
names = ["DarkSoulsIII.exe"]

save_location_windows = "%APPDATA%/DarkSoulsIII"
save_type = "folder"

# Autosplitter is in autosplitter.toml
# Bosses are in bosses.toml
# Presets are in presets.toml
# etc.
```

---

## Plugin Loading

### Load Order

1. Parse `plugin.toml` (main manifest)
2. Load `bosses.toml` → extend `manifest.bosses`
3. Load `presets.toml` → extend `manifest.presets`
4. Load `autosplitter.toml` → set `manifest.autosplitter`
5. Load `checkpoints.toml` → extend `manifest.checkpoints`
6. Load `flags.toml` → extend `manifest.known_flags`
7. Load `tools.toml` → extend `manifest.tools`
8. Apply user overrides
9. Convert to runtime types

### Merging Behavior

- **Arrays** (`bosses`, `presets`, etc.): Merged/extended
- **Tables** (`autosplitter`): Replaced if modular file exists
- **Inline + Modular**: Both are merged

---

## Creating a Plugin

### Step 1: Create Folder

```
plugins/
└── my-game/
    └── plugin.toml
```

### Step 2: Define Manifest

```toml
[plugin]
id = "my-game"
name = "My Game"
version = "1.0.0"
author = "Your Name"

[process]
names = ["mygame.exe"]
```

### Step 3: Add Bosses

```toml
# In bosses.toml or inline in plugin.toml

[[bosses]]
id = "boss_1"
name = "First Boss"
required = true
flag_id = 1000

[[bosses]]
id = "boss_2"
name = "Second Boss"
required = true
flag_id = 2000
```

### Step 4: Create Presets

```toml
# In presets.toml or inline

[[presets]]
id = "any-percent"
name = "Any%"
boss_ids = ["boss_1", "boss_2"]
```

### Step 5: Add Autosplitter (Optional)

Requires memory research for your game.

### Step 6: Test

1. Place in `plugins/` folder
2. Restart NYA Core
3. Select game
4. Verify bosses and presets

---

## Best Practices

1. **Unique IDs** - Use lowercase with hyphens
2. **Modular Files** - Use for large boss lists (10+)
3. **Accurate Flags** - Test flag IDs thoroughly
4. **Multiple Patterns** - Include fallbacks for game versions
5. **Clear Descriptions** - Help users understand presets
6. **Complete Boss Lists** - Include all bosses for the game
7. **Order Field** - Set logical display order
8. **Images** - Add boss images for visual identification

---

## Contributing

1. Fork [NYA-Core-Assets](https://github.com/valkyaha/NYA-Core-Assets)
2. Create plugin folder
3. Add manifest and data files
4. Test thoroughly
5. Submit pull request

### Checklist

- [ ] Valid TOML syntax
- [ ] All bosses have unique IDs
- [ ] Preset boss_ids reference valid bosses
- [ ] Autosplitter patterns tested
- [ ] Process names correct
- [ ] Images included (optional)
