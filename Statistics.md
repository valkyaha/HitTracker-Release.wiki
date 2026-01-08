# Statistics

NYA Core tracks comprehensive statistics for all your runs, with separate tracking for practice mode.

## Accessing Statistics

1. Click the Statistics tab in the sidebar
2. View overall lifetime stats at the top
3. Select specific game/preset for detailed breakdown
4. Switch between Main Stats and Practice Stats

## Lifetime Statistics

Global statistics across all games and presets:

| Statistic | Description |
|-----------|-------------|
| Total Hits | Sum of all hits ever taken |
| Total Resets | Number of times runs were reset |
| Runs Completed | Successfully finished runs |
| Lifetime Playtime | Cumulative time spent |
| Current Streak | Consecutive days played |
| Best Streak | Longest consecutive days |
| No-Hit Completions | Lifetime no-hit run completions |

## Run Statistics

### Per-Game Metrics

| Metric | Description |
|--------|-------------|
| Total Attempts | All run starts for this game |
| Completed Runs | Runs finished to the final split |
| Completion Rate | Percentage of completed runs |
| Personal Best | Lowest total hits in completed run |
| Average Hits | Mean hits across completed runs |
| Worst Run | Highest hits in completed run |
| Best Time | Fastest completed run |
| Average Time | Mean completion time |

### Attempt Tracking

Every run attempt is recorded:
- When it started
- Where it ended (which split)
- Total hits at reset/completion
- Time elapsed

## Split Statistics

Each split tracks individual performance:

| Statistic | Description |
|-----------|-------------|
| Current Hits | Hits on this attempt |
| PB Hits | Best in any completed run |
| Gold Hits | Best ever (any attempt) |
| Average Hits | Mean across all attempts |
| Reset Count | Times run ended here |

### Delta Comparison

Visual comparison against selected method:

| Delta | Color | Meaning |
|-------|-------|---------|
| -X | Green | X hits ahead of comparison |
| +X | Red | X hits behind comparison |
| 0 | White | On pace with comparison |
| Gold | Gold | New personal best segment |

## Personal Bests

### PB Management

View and manage your personal bests:
- Current PB per game/preset
- PB hit count per split
- PB time per split
- Historical PBs (previous records)

### Saving PBs

PBs are saved automatically when:
1. Run is completed (final split finished)
2. Total hits are lower than current PB
3. Or no PB exists yet

### Deleting PBs

1. Go to Statistics > Personal Bests
2. Select game/preset
3. Click delete icon on PB
4. Confirm deletion

## Advanced Statistics

### Most Reset Splits

Identify problem areas:
- Splits where runs end most frequently
- Helps focus practice on weak points
- Sorted by reset frequency

### Hardest Splits

Analysis of difficulty:
- Splits with highest average hits
- Indicates where damage is taken
- Compare against your PB

### Session Statistics

Per-session tracking:
- Today's attempts
- Today's completions
- Session playtime
- Session best run

### Yearly Statistics ("Wrapped")

Annual summary statistics:
- Year's total attempts
- Year's completions
- Year's best runs
- Year-over-year comparison
- Playtime trends

## Practice Statistics

Separate tracking for practice mode runs:

| Statistic | Description |
|-----------|-------------|
| Games Practiced | Number of different games |
| Splits Practiced | Total splits attempted |
| Practice Hits | Hits taken in practice |
| Hardest Practice Splits | Most difficult in practice |

### Why Separate?

- Practice doesn't affect main stats
- Experiment freely without consequences
- Track improvement over practice sessions
- Compare practice vs real attempts

### Viewing Practice Stats

1. Go to Statistics
2. Click "Practice Stats" tab
3. View practice-specific metrics

### Clearing Practice Stats

1. Statistics > Practice Stats
2. Click "Clear Practice Stats"
3. Confirm - this only affects practice data

## Multi-Run Statistics

Dedicated tracking for multi-run sessions:

| Statistic | Description |
|-----------|-------------|
| Multi-Runs Started | Total multi-run attempts |
| Multi-Runs Completed | Successfully finished |
| Best Multi-Run Hits | Lowest total across all games |
| Best Multi-Run Time | Fastest completion |

### Per-Preset Stats

Each multi-run preset tracks:
- Attempts with this preset
- Completions
- Best performance
- Per-game breakdowns

## Exporting Data

### Export Options

1. Go to Settings > Data
2. Click "Export"
3. Select what to export:
   - Statistics
   - Custom Games
   - Presets
   - Settings

### Export Format

Data exports as JSON:

```json
{
  "statistics": {
    "lifetime": { ... },
    "games": [ ... ],
    "splits": [ ... ]
  },
  "exported_at": "2024-01-15T14:30:00Z"
}
```

### Import Data

1. Settings > Data
2. Click "Import"
3. Select JSON file
4. Confirm import

## Data Management

### Clearing Statistics

#### Clear Specific Game

1. Statistics > Select game
2. Click "Clear Stats"
3. Confirm - clears only this game's stats

#### Clear All Statistics

1. Settings > Data > Danger Zone
2. Click "Clear All Statistics"
3. Type confirmation
4. All stats permanently deleted

### Factory Reset

Complete app reset:

1. Settings > Data > Danger Zone
2. Click "Factory Reset"
3. Confirm twice
4. All data deleted, app returns to fresh state

**Warning**: Factory reset deletes:
- All statistics and PBs
- Custom games and presets
- Multi-run presets
- Theme and settings
- Current run progress

## Analysis Tips

### Identifying Weak Splits

1. Check "Most Reset Splits" to see where runs end
2. Compare your average to your PB per split
3. Identify high-variance splits (inconsistent performance)
4. Focus practice on these areas

### Setting Goals

Based on your statistics:

1. **Current average**: 45 total hits
2. **Personal best**: 32 hits
3. **Sum of best**: 24 hits (theoretical perfect)
4. **Goal**: Consistent sub-40, then sub-35

### Tracking Improvement

- Compare weekly/monthly averages
- Track completion rate over time
- Note when PBs are set
- Review session performance

## Charts and Visualization

### Hit Distribution

Histogram showing distribution of completion hits:
- X-axis: Hit count ranges
- Y-axis: Number of runs
- Shows consistency and variance

### Progress Over Time

Line graph showing:
- PB improvements over time
- Average performance trends
- Completion rate changes

### Split Comparison

Bar chart comparing:
- Your average vs PB per split
- Highlights improvement opportunities
- Shows consistency per split

## Backup and Recovery

### Automatic Backups

Statistics backed up automatically:
- Every 5 minutes during use
- On application close
- Before any clear/delete operation

### Backup Location

Windows: `%APPDATA%/NYA Core/backups/`
Linux: `~/.config/nya-core/backups/`

### Restoring from Backup

1. Locate backup file in backup folder
2. Use Settings > Data > Import
3. Select backup JSON file
4. Confirm restoration
