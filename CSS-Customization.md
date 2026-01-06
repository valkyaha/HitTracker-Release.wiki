# CSS Customization

NYA Core OBS overlays are fully customizable using CSS.

## CSS Variables

All overlays use CSS custom properties:

```css
:root {
  /* Colors */
  --background-primary: #1a1a2e;
  --background-secondary: #16213e;
  --text-primary: #ffffff;
  --text-secondary: #a0a0a0;
  --accent-color: #e94560;
  --success-color: #4ecca3;
  --warning-color: #ffc107;
  --error-color: #ff6b6b;

  /* Typography */
  --font-family: 'Segoe UI', sans-serif;
  --font-size-base: 16px;
  --font-size-large: 24px;
  --font-size-small: 12px;

  /* Spacing */
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;

  /* Borders */
  --border-radius: 8px;
  --border-color: #2a2a4a;
}
```

## Counter Overlay

### Structure

```html
<div class="counter-container">
  <div class="split-name">Boss Name</div>
  <div class="hits-display">
    <span class="hits-value">5</span>
    <span class="hits-label">HITS</span>
  </div>
  <div class="total-display">
    <span class="total-value">25</span>
  </div>
  <div class="timer">12:34.567</div>
  <div class="pb-delta ahead">-3</div>
</div>
```

### Custom Styles

```css
.hits-value {
  font-size: 72px;
  font-weight: bold;
  color: var(--accent-color);
}

.pb-delta.ahead {
  color: #4ecca3;
  text-shadow: 0 0 10px #4ecca3;
}

.pb-delta.behind {
  color: #ff6b6b;
}
```

## Splits Overlay

### Structure

```html
<div class="splits-container">
  <div class="split-item completed">
    <img class="split-image" src="...">
    <span class="split-name">Boss 1</span>
    <span class="split-hits">3</span>
    <span class="split-delta">+1</span>
  </div>
  <div class="split-item current">...</div>
  <div class="split-item upcoming">...</div>
</div>
```

### Custom Styles

```css
.split-item.completed {
  opacity: 0.7;
  background: rgba(78, 204, 163, 0.1);
}

.split-item.current {
  background: var(--accent-color);
  transform: scale(1.02);
}

.split-item.gold .split-delta {
  color: gold;
  font-weight: bold;
}
```

## Animations

### Pulse on Update

```css
@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.1); }
}

.hits-value.updated {
  animation: pulse 0.3s ease;
}
```

### Glow Effect

```css
@keyframes glow {
  0%, 100% { box-shadow: 0 0 5px var(--accent-color); }
  50% { box-shadow: 0 0 20px var(--accent-color); }
}

.counter-container.active {
  animation: glow 2s infinite;
}
```

## Transparency

### Transparent Background

```css
body {
  background: transparent !important;
}

.counter-container {
  background: rgba(26, 26, 46, 0.8);
}
```

### Green Screen

```css
body {
  background: #00ff00 !important;
}
```

## Google Fonts

```css
@import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');

.counter-container {
  font-family: 'Press Start 2P', cursive;
}
```

### Popular Fonts

- **Roboto Mono** - Clean monospace
- **Press Start 2P** - Retro pixel
- **Bebas Neue** - Bold display
- **Orbitron** - Sci-fi
- **VT323** - Terminal style

## URL Parameters

Pass CSS via URL:

```
http://localhost:8085/overlay/counter?css=.hits-value{color:red}
```

## Theme Examples

### Minimal Dark

```css
:root {
  --background-primary: #000000;
  --text-primary: #ffffff;
  --accent-color: #ff0000;
}

.counter-container {
  background: transparent;
  border: 2px solid var(--accent-color);
}
```

### Glassmorphism

```css
.counter-container {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
}
```

## Debugging

1. Open overlay URL in browser
2. Press F12 for DevTools
3. Inspect elements
4. Test CSS changes live
