# CSS Customization

Complete reference for customizing NYA Core OBS overlays with CSS.

---

## CSS Variables Reference

### Hit Counter Variables

```css
:root {
  /* Container */
  --font-family: 'Segoe UI', Arial, sans-serif;
  --padding: 20px;
  --bg-color: rgba(0, 0, 0, 0.7);
  --bg-image: none;
  --border-radius: 10px;

  /* Hit Display */
  --hit-size: 72px;
  --hit-color: #ff5555;
  --hits-font-weight: bold;
  --hits-text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
  --hits-letter-spacing: normal;
  --hits-text-transform: none;
  --hits-line-height: 1.2;

  /* Labels */
  --label-font-size: 14px;
  --label-color: #888;
  --label-font-weight: normal;
  --label-text-transform: uppercase;
  --label-letter-spacing: 2px;
  --label-text-shadow: none;
  --label-line-height: 1.2;

  /* Timer */
  --timer-size: 24px;
  --timer-color: #4CAF50;
  --timer-font-weight: normal;
  --timer-font-family: monospace;
  --timer-text-shadow: none;
  --timer-letter-spacing: normal;
  --timer-text-transform: none;
  --timer-line-height: 1.2;

  /* Game Name */
  --game-name-size: 18px;
  --game-color: #00bcd4;
  --game-font-weight: normal;
  --game-text-shadow: none;
  --game-letter-spacing: normal;
  --game-text-transform: none;
  --game-line-height: 1.2;

  /* Animation */
  --anim-duration: 300ms;
  --anim-easing: ease-out;
}
```

### Progress Bar Variables

```css
:root {
  /* Container */
  --font-family: 'Segoe UI', Arial, sans-serif;
  --padding: 15px;
  --bg-color: rgba(0, 0, 0, 0.7);
  --bg-image: none;
  --border-radius: 8px;
  --text-color: #888;

  /* Progress Bar */
  --progress-height: 20px;
  --progress-bg: #333;
  --progress-bg-image: none;
  --progress-radius: 4px;
  --progress-fill: linear-gradient(90deg, #4CAF50, #4CAF50);
  --progress-fill-image: none;
  --progress-text-color: white;
  --progress-hit-color: #ef4444;

  /* Header */
  --header-font-size: 12px;
  --header-color: #888;
  --header-font-weight: 400;
  --header-text-shadow: none;
  --header-letter-spacing: 0;
  --header-text-transform: none;
  --splits-color: #888;
  --hits-color: #888;

  /* Percentage */
  --percent-font-size: 14px;
  --percent-color: white;
  --percent-font-weight: 400;
  --percent-text-shadow: none;
  --percent-letter-spacing: 0;
  --percent-text-transform: none;
}
```

### Game Tabs Variables

```css
:root {
  /* Typography */
  --font-family: 'Segoe UI', Arial, sans-serif;
  --font-size: 14px;

  /* Tab Colors */
  --tab-bg: rgba(50, 50, 50, 0.8);
  --tab-active-bg: rgba(0, 188, 212, 0.3);
  --tab-completed-bg: rgba(50, 180, 80, 0.3);
  --tab-hit-bg: rgba(220, 50, 50, 0.3);
  --text-color: #ffffff;
  --hits-color: #ff5555;

  /* Tab Styling */
  --border-radius: 6px;
  --layout: row;                    /* row | column */
  --tab-size: 40px;
  --tab-opacity: 1;
  --tab-border-width: 2px;
  --tab-gap: 8px;

  /* Border Colors */
  --idle-border: #555555;
  --active-border: #00bcd4;
  --hit-border: #dc3232;
  --completed-border: #32b450;

  /* Container */
  --container-bg: transparent;
  --container-padding: 0px;
  --container-border-radius: 8px;

  /* Text */
  --name-font-size: 14px;
  --hits-font-size: 12px;
  --text-letter-spacing: 0px;
  --text-transform: none;
}
```

### Splits Variables

```css
:root {
  /* Typography */
  --font-family: 'Segoe UI', Arial, sans-serif;
  --font-size: 14px;
  --hit-font-size: 14px;

  /* Font Weights */
  --header-font-weight: 700;
  --name-font-weight: 400;
  --hits-font-weight: 700;

  /* Container */
  --container-bg: rgba(26, 26, 46, 0.75);
  --container-padding: 12px;
  --border-radius: 8px;

  /* Split Rows */
  --split-bg: #2a2a3e;
  --split-gap: 3px;
  --split-padding: 6px;
  --row-height: auto;

  /* Colors */
  --header-color: #00bcd4;
  --text-color: #dddddd;

  /* Current Split */
  --current-color: #00bcd4;
  --current-text-color: #00bcd4;
  --current-bg: rgba(0, 188, 212, 0.25);

  /* Completed Split */
  --completed-color: #32b450;
  --completed-text-color: #32b450;
  --completed-bg: rgba(50, 180, 80, 0.2);

  /* Hit Split */
  --hit-color: #ff5555;
  --hit-text-color: #ff5555;
  --hit-bg: rgba(255, 85, 85, 0.25);

  /* PB Comparison */
  --pb-better: #32b450;
  --pb-equal: #32b450;
  --pb-worse: #ff5555;

  /* Separators */
  --separator-color: #444444;

  /* Animation */
  --flash-duration: 500ms;

  /* Images */
  --image-width: 24px;
  --image-height: 24px;
  --image-fit: contain;

  /* Text */
  --name-min-width: 60px;
}
```

---

## CSS Classes Reference

### Hit Counter Classes

#### Container

```css
.scale-wrapper {
  /* Handles scaling in standalone and composite modes */
  display: inline-block;
  position: absolute;
  top: 0;
  left: 0;
  transform-origin: top left;
}

.container {
  /* Main counter container */
  padding: var(--padding);
  background: var(--bg-color);
  background-image: var(--bg-image);
  background-size: cover;
  border-radius: var(--border-radius);
  display: inline-flex;
  flex-direction: column;
  align-items: center;
  gap: 5px;
}

.container.horizontal {
  /* Horizontal layout variant */
  flex-direction: row;
  gap: 20px;
}

.container.compact {
  /* Compact layout with wrapping */
  flex-direction: row;
  flex-wrap: wrap;
  justify-content: center;
  gap: 10px;
}
```

#### Display Elements

```css
.hits {
  /* Main hit counter display */
  font-size: var(--hit-size);
  font-weight: var(--hits-font-weight);
  color: var(--hit-color);
  text-shadow: var(--hits-text-shadow);
  letter-spacing: var(--hits-letter-spacing);
  text-transform: var(--hits-text-transform);
  line-height: var(--hits-line-height);
}

.label {
  /* Label text (e.g., "HITS") */
  font-size: var(--label-font-size);
  font-weight: var(--label-font-weight);
  color: var(--label-color);
  text-transform: var(--label-text-transform);
  letter-spacing: var(--label-letter-spacing);
  text-shadow: var(--label-text-shadow);
  line-height: var(--label-line-height);
}

.timer {
  /* Timer display */
  font-size: var(--timer-size);
  font-weight: var(--timer-font-weight);
  font-family: var(--timer-font-family);
  color: var(--timer-color);
  text-shadow: var(--timer-text-shadow);
  letter-spacing: var(--timer-letter-spacing);
  text-transform: var(--timer-text-transform);
  line-height: var(--timer-line-height);
  margin-top: 10px;
}

.game {
  /* Game name display */
  font-size: var(--game-name-size);
  font-weight: var(--game-font-weight);
  color: var(--game-color);
  text-shadow: var(--game-text-shadow);
  letter-spacing: var(--game-letter-spacing);
  text-transform: var(--game-text-transform);
  line-height: var(--game-line-height);
  margin-top: 5px;
}

.hidden {
  display: none !important;
}
```

### Progress Bar Classes

```css
.container {
  /* Progress bar container */
  padding: var(--padding);
  background: var(--bg-color);
  background-image: var(--bg-image);
  background-size: cover;
  border-radius: var(--border-radius);
  width: 400px;
}

.header {
  /* Header with splits/hits info */
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
  font-size: var(--header-font-size);
  color: var(--header-color);
  font-weight: var(--header-font-weight);
  text-shadow: var(--header-text-shadow);
  letter-spacing: var(--header-letter-spacing);
  text-transform: var(--header-text-transform);
}

.header #splits { color: var(--splits-color); }
.header #hits { color: var(--hits-color); }

.progress-bar {
  /* Progress bar track */
  width: 100%;
  height: var(--progress-height);
  min-height: 20px;
  background: var(--progress-bg);
  background-image: var(--progress-bg-image);
  background-size: cover;
  border-radius: var(--progress-radius);
  overflow: hidden;
  display: flex;
}

.progress-segment {
  /* Individual progress segment */
  height: 100%;
  transition: width 0.3s ease;
}

.progress-segment.normal {
  /* Completed segment */
  background: var(--progress-fill);
  background-image: var(--progress-fill-image);
  background-size: cover;
}

.progress-segment.hit {
  /* Hit segment (red) */
  background: var(--progress-hit-color);
}

.progress-segment.pending {
  /* Pending segment */
  background: transparent;
}

.progress-text {
  /* Percentage text */
  text-align: center;
  color: var(--percent-color);
  font-size: var(--percent-font-size);
  font-weight: var(--percent-font-weight);
  text-shadow: var(--percent-text-shadow);
  letter-spacing: var(--percent-letter-spacing);
  text-transform: var(--percent-text-transform);
  margin-top: 5px;
}
```

### Game Tabs Classes

```css
.container {
  /* Tabs container */
  display: inline-block;
  background: var(--container-bg);
  padding: var(--container-padding);
  border-radius: var(--container-border-radius);
  background-size: cover;
  background-position: center;
}

.tabs {
  /* Tab row/column container */
  display: flex;
  flex-direction: var(--layout);
  gap: var(--tab-gap);
  flex-wrap: wrap;
  align-content: flex-start;
  min-height: 30px;
}

.tab {
  /* Individual tab/badge */
  padding: 10px 15px;
  border-radius: var(--border-radius);
  background: var(--tab-bg);
  color: var(--text-color);
  font-size: var(--font-size);
  display: flex;
  flex-direction: column;
  align-items: center;
  transition: all 0.2s ease;
  border: var(--tab-border-width) solid var(--idle-border);
  opacity: var(--tab-opacity);
  min-width: 60px;
  max-width: 150px;
  flex-shrink: 0;
}

/* Tab States */
.tab.current { border-color: var(--active-border); }
.tab.IDLE { border-color: var(--idle-border); }
.tab.COMPLETED {
  background: var(--tab-completed-bg);
  border-color: var(--completed-border);
}
.tab.ACTIVE {
  background: var(--tab-active-bg);
  border-color: var(--active-border);
}
.tab.HIT {
  background: var(--tab-hit-bg);
  border-color: var(--hit-border);
  animation: pulse 0.5s ease-in-out infinite;
}

.tab-image {
  /* Game icon/image */
  width: var(--tab-size);
  height: var(--tab-size);
  margin-bottom: 5px;
  border-radius: 4px;
  object-fit: contain;
}

.tab-image.hidden { display: none; }

.tab-name {
  /* Game name text */
  font-size: var(--name-font-size);
  font-weight: bold;
  text-align: center;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  max-width: 100%;
  letter-spacing: var(--text-letter-spacing);
  text-transform: var(--text-transform);
}

.tab-hits {
  /* Hits count display */
  font-size: var(--hits-font-size);
  margin-top: 2px;
  color: var(--hits-color);
  letter-spacing: var(--text-letter-spacing);
}

.tab-hits.hidden { display: none; }

.tab-status {
  /* Status text */
  font-size: 10px;
  margin-top: 2px;
  text-transform: uppercase;
  opacity: 0.8;
}

.tab-status.hidden { display: none; }
```

### Splits Classes

```css
.container {
  /* Splits container */
  display: block;
  width: 100%;
  max-width: 100%;
  padding: var(--container-padding);
  background: var(--container-bg);
  border-radius: var(--border-radius);
  background-size: cover;
  background-position: center;
  box-sizing: border-box;
}

.header {
  /* Header row */
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
  padding-bottom: 8px;
  border-bottom: 1px solid #444;
}

.title {
  /* Title text */
  font-size: calc(var(--font-size) + 2px);
  font-weight: var(--header-font-weight);
  color: var(--header-color);
  text-transform: uppercase;
}

.progress-text {
  /* Progress percentage */
  font-size: var(--font-size);
  color: #888;
}

#splits {
  /* Splits list container */
  display: flex;
  flex-direction: column;
  gap: var(--split-gap);
}

.split {
  /* Individual split row */
  display: flex;
  align-items: center;
  padding: var(--split-padding) calc(var(--split-padding) + 4px);
  border-radius: 4px;
  background: var(--split-bg);
  color: var(--text-color);
  transition: background 0.2s, box-shadow 0.2s;
  height: var(--row-height);
  min-height: 0;
}

/* Split States */
.split.current {
  background: var(--current-bg);
  border-left: 3px solid var(--current-color);
}

.split.completed {
  background: var(--completed-bg);
  border-left: 3px solid var(--completed-color);
}

.split.has-hits {
  background: var(--hit-bg);
  border-left: 3px solid var(--hit-color);
}

.split.flash {
  animation: hit-flash var(--flash-duration) ease-out;
}

/* Split Elements */
.split-image {
  /* Split game icon */
  width: var(--image-width);
  height: var(--image-height);
  margin-right: 8px;
  border-radius: 4px;
  object-fit: var(--image-fit);
  flex-shrink: 0;
}

.split-icon {
  /* Status icon */
  width: 20px;
  margin-right: 8px;
  text-align: center;
  font-size: var(--font-size);
}

/* Icon colors by state */
.split.current .split-icon { color: var(--current-color); }
.split.completed .split-icon { color: var(--completed-color); }
.split.has-hits .split-icon { color: var(--hit-color); }
.split:not(.current):not(.completed):not(.has-hits) .split-icon { color: #666; }

.split-name {
  /* Split name text */
  flex: 1;
  min-width: var(--name-min-width);
  font-size: var(--font-size);
  font-weight: var(--name-font-weight);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* Text overflow modes */
.split-name.wrap {
  white-space: normal;
  word-wrap: break-word;
  overflow: visible;
  text-overflow: clip;
}

.split-name.scroll {
  overflow-x: auto;
  scrollbar-width: thin;
  text-overflow: clip;
}

.split-name.clip {
  text-overflow: clip;
}

/* Name colors by state */
.split.current .split-name { color: var(--current-text-color); }
.split.completed .split-name {
  color: var(--completed-text-color);
  text-decoration: line-through;
}
.split.has-hits .split-name { color: var(--hit-text-color); }

.split-hits {
  /* Hit count for split */
  font-size: var(--hit-font-size);
  font-weight: var(--hits-font-weight);
  margin-left: 8px;
  white-space: nowrap;
}

.split-hits.zero { color: #666; }
.split.current .split-hits { color: var(--current-text-color); }
.split.completed .split-hits { color: var(--completed-text-color); }
.split.has-hits .split-hits { color: var(--hit-text-color); }

/* PB Comparison */
.pb {
  font-size: 11px;
  margin-left: 4px;
}

.pb.better { color: var(--pb-better); }
.pb.equal { color: var(--pb-equal); }
.pb.worse { color: var(--pb-worse); }

/* Separators */
.separator {
  height: 1px;
  background: var(--separator-color);
  margin: 2px 0;
}

.separator.dashed {
  height: 0;
  border-top: 1px dashed var(--separator-color);
  background: none;
}

.separator.dotted {
  height: 0;
  border-top: 1px dotted var(--separator-color);
  background: none;
}

.separator.custom {
  height: auto;
  background: none;
  text-align: center;
  color: var(--separator-color);
  font-size: calc(var(--font-size) - 2px);
  padding: 2px 0;
}

.separator.image {
  height: auto;
  background: none;
  text-align: center;
  padding: 4px 0;
}

.separator.image img {
  max-width: 100%;
  object-fit: contain;
}
```

---

## Animation Keyframes

### Hit Counter Animations

```css
@keyframes anim-pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.1); }
}

@keyframes anim-flash {
  0% { opacity: 1; }
  25% { opacity: 0.3; }
  50% { opacity: 1; }
  75% { opacity: 0.3; }
  100% { opacity: 1; }
}

@keyframes anim-bounce {
  0%, 100% { transform: translateY(0); }
  25% { transform: translateY(-10px); }
  50% { transform: translateY(0); }
  75% { transform: translateY(-5px); }
}

@keyframes anim-shake {
  0%, 100% { transform: translateX(0); }
  20% { transform: translateX(-5px); }
  40% { transform: translateX(5px); }
  60% { transform: translateX(-5px); }
  80% { transform: translateX(5px); }
}

@keyframes anim-fade {
  0% { opacity: 0.5; }
  100% { opacity: 1; }
}

@keyframes anim-slide {
  0% { transform: translateX(-20px); opacity: 0; }
  100% { transform: translateX(0); opacity: 1; }
}
```

### Game Tabs Animation

```css
@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.02); }
}
```

### Splits Animation

```css
@keyframes hit-flash {
  0% {
    background: rgba(255, 85, 85, 0.6);
    box-shadow: 0 0 12px rgba(255, 85, 85, 0.8);
    transform: scale(1.02);
  }
  100% {
    background: var(--hit-bg);
    box-shadow: none;
    transform: scale(1);
  }
}
```

### Animation Classes

```css
.animate-pulse { animation: anim-pulse var(--anim-duration) var(--anim-easing); }
.animate-flash { animation: anim-flash var(--anim-duration) var(--anim-easing); }
.animate-bounce { animation: anim-bounce var(--anim-duration) var(--anim-easing); }
.animate-shake { animation: anim-shake var(--anim-duration) var(--anim-easing); }
.animate-fade { animation: anim-fade var(--anim-duration) var(--anim-easing); }
.animate-slide { animation: anim-slide var(--anim-duration) var(--anim-easing); }
```

---

## Color Reference

### Primary Colors

| Color | Hex | Usage |
|-------|-----|-------|
| Cyan | #00bcd4 | Active/current state, accent |
| Green | #32b450 | Completed, success |
| Red | #ff5555 | Hits, errors |
| Orange | #ff9800 | Warnings |
| White | #ffffff | Primary text |
| Gray | #888888 | Secondary text |

### Background Colors

| Color | Hex | Usage |
|-------|-----|-------|
| Dark overlay | rgba(0,0,0,0.7) | Counter background |
| Container | rgba(26,26,46,0.75) | Splits container |
| Row | #2a2a3e | Split row background |
| Dark | #1a1a2e | Primary dark |

### State Colors

| State | Border | Background | Text |
|-------|--------|------------|------|
| Current | #00bcd4 | rgba(0,188,212,0.25) | #00bcd4 |
| Completed | #32b450 | rgba(50,180,80,0.2) | #32b450 |
| Hit | #ff5555 | rgba(255,85,85,0.25) | #ff5555 |
| Idle | #555555 | transparent | #dddddd |

---

## Theme Examples

### Minimal Dark

```css
:root {
  --bg-color: transparent;
  --hit-color: #ffffff;
  --hit-size: 96px;
  --label-color: #666;
  --timer-color: #888;
}

.container {
  border: 2px solid #333;
}
```

### Neon Glow

```css
:root {
  --hit-color: #00ff00;
  --hits-text-shadow: 0 0 10px #00ff00, 0 0 20px #00ff00;
  --timer-color: #00ffff;
  --timer-text-shadow: 0 0 10px #00ffff;
}

.container {
  border: 2px solid #00ff00;
  box-shadow: 0 0 20px rgba(0, 255, 0, 0.3);
}
```

### Retro Pixel

```css
@import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');

:root {
  --font-family: 'Press Start 2P', cursive;
  --hit-size: 48px;
  --bg-color: #000000;
  --hit-color: #00ff00;
  --border-radius: 0;
}

.container {
  border: 4px solid #00ff00;
  image-rendering: pixelated;
}
```

### Glassmorphism

```css
.container {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
}
```

### Gradient Fill

```css
:root {
  --progress-fill: linear-gradient(90deg, #ff6b6b, #feca57, #48dbfb, #ff9ff3);
  --hit-color: transparent;
  --hits-text-shadow: none;
}

.hits {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
```

---

## Google Fonts

### Adding Fonts

```css
@import url('https://fonts.googleapis.com/css2?family=Roboto+Mono&display=swap');

:root {
  --font-family: 'Roboto Mono', monospace;
  --timer-font-family: 'Roboto Mono', monospace;
}
```

### Popular Streaming Fonts

| Font | Style | Import URL |
|------|-------|------------|
| Roboto Mono | Clean monospace | `family=Roboto+Mono` |
| Press Start 2P | Retro pixel | `family=Press+Start+2P` |
| Bebas Neue | Bold display | `family=Bebas+Neue` |
| Orbitron | Sci-fi | `family=Orbitron` |
| VT323 | Terminal | `family=VT323` |
| Fira Code | Code | `family=Fira+Code` |
| JetBrains Mono | Developer | `family=JetBrains+Mono` |

---

## Transparency

### Transparent Background

```css
body {
  background: transparent !important;
}

.container {
  background: rgba(0, 0, 0, 0.5);
}
```

### Green Screen

```css
body {
  background: #00ff00 !important;
}
```

### Blue Screen

```css
body {
  background: #0000ff !important;
}
```

---

## URL Parameters

Pass CSS via URL query string:

```
http://localhost:8085/overlay/counter?css=.hits{color:red}
```

### URL Encoding

| Character | Encoded |
|-----------|---------|
| Space | `%20` |
| `#` | `%23` |
| `:` | `%3A` |
| `;` | `%3B` |
| `{` | `%7B` |
| `}` | `%7D` |

### Example

```
?css=.hits%7Bcolor%3A%23ff0000%7D
```

Decodes to:
```css
.hits{color:#ff0000}
```

---

## Debugging

### Browser DevTools

1. Open overlay URL in browser
2. Press F12 for DevTools
3. Use Elements panel to inspect
4. Edit CSS live in Styles panel

### Common Issues

| Issue | Solution |
|-------|----------|
| Styles not applying | Check CSS specificity, use `!important` |
| Fonts not loading | Verify font URL, check network tab |
| Animations stuttering | Use `transform`/`opacity` only |
| Background showing | Set `body { background: transparent }` |

### Performance Tips

1. Avoid animating `width`, `height`
2. Use `transform` and `opacity` for animations
3. Add `will-change` for heavy animations
4. Limit shadow complexity
