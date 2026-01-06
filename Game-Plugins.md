# Game Plugins

Game plugins define support for specific games using TOML configuration files. These are static files that don't execute code.

## Overview

TOML plugins provide:
- Boss/split definitions
- Speedrun category presets
- Autosplitter configuration
- Save location paths

## Plugin Structure

```
plugins/
└── game-id/
    └── plugin.toml
```

## Plugin Manifest

### Basic Information

```toml
[plugin]
id = "dark-souls-3"
name = "Dark Souls III"
version = "1.0.0"
author = "NYA Core Team"
description = "Support for Dark Souls III"
```

### Process Detection

```toml
[process]
names = ["DarkSoulsIII.exe", "darksoulsiii.exe"]
```

### Autosplitter Configuration

```toml
[autosplitter]
enabled = true
algorithm = "category_decomposition"

[[autosplitter.patterns]]
name = "event_flags"
pattern = "48 8B 0D ?? ?? ?? ?? 48 85 C9 74 ??"
offset = 3
relative = true

[autosplitter.config]
base_offset = 0
category_size = 0x180
```

### Boss Definitions

```toml
[[bosses]]
id = "iudex_gundyr"
name = "Iudex Gundyr"
location = "Cemetery of Ash"
flag_id = 13000800
required = true
dlc = false

[[bosses]]
id = "sister_friede"
name = "Sister Friede"
location = "Painted World"
flag_id = 45000800
required = false
dlc = true
dlc_name = "Ashes of Ariandel"
```

### Presets

```toml
[[presets]]
id = "any_percent"
name = "Any%"
description = "Beat the game as fast as possible"
bosses = ["iudex_gundyr", "vordt", "dancer", "princes", "soul_of_cinder"]

[[presets]]
id = "all_bosses"
name = "All Bosses"
description = "Defeat all required bosses"
include_required = true
include_dlc = false

[[presets]]
id = "all_bosses_dlc"
name = "All Bosses + DLC"
include_required = true
include_dlc = true
```

## Autosplitter Algorithms

### Category Decomposition

Used by: Dark Souls III, Sekiro

```toml
[autosplitter]
algorithm = "category_decomposition"

[autosplitter.config]
category_size = 0x180
entry_size = 4
divisor_10m = 10000000
divisor_1k = 1000
```

### Binary Tree

Used by: Elden Ring, Armored Core VI

```toml
[autosplitter]
algorithm = "binary_tree"

[autosplitter.config]
divisor = 10000
left_offset = 0x8
right_offset = 0x10
data_offset = 0x18
```

### Offset Table

Used by: Dark Souls Remastered

```toml
[autosplitter]
algorithm = "offset_table"

[autosplitter.config]
group_offset = 0
area_offset = 0x4
```

### Kill Counter

Used by: Dark Souls II SOTFS

```toml
[autosplitter]
algorithm = "kill_counter"

[autosplitter.config]
counter_offset = 0x8
```

## Memory Patterns

Patterns use hex bytes with `??` wildcards:

```toml
[[autosplitter.patterns]]
name = "world_chr_man"
pattern = "48 8B 05 ?? ?? ?? ?? 48 85 C0 74 0F"
offset = 3
relative = true
```

- `??` matches any byte
- `offset` - bytes after pattern start
- `relative` - RIP-relative addressing

## Creating a Plugin

1. Create folder: `plugins/your-game-id/`
2. Create `plugin.toml`
3. Define bosses with flag IDs
4. Create presets
5. Add autosplitter config (if applicable)
6. Test thoroughly

## Finding Flag IDs

Tools for finding boss flags:
- Cheat Engine
- Game-specific practice tools
- Memory scanners

Process:
1. Identify potential addresses
2. Monitor during boss fight
3. Confirm value changes on defeat

## Contributing

1. Fork [NYA-Core-Assets](https://github.com/valkyaha/NYA-Core-Assets)
2. Add/update plugin
3. Test thoroughly
4. Submit pull request

## Best Practices

1. **Unique IDs** - Use lowercase with hyphens
2. **Accurate Flags** - Test flag IDs thoroughly
3. **Multiple Patterns** - Include fallbacks for versions
4. **Clear Descriptions** - Help users understand presets
5. **Complete Boss Lists** - Include all bosses
