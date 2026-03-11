# Design System Reference

This document defines the visual design system for all Cheil Germany scrollytelling websites. The default style is "Dark & Techy" — the recommended starting point. Alternative style variants are listed at the bottom.

---

## CSS Variables (Root)

```css
:root {
  --bg: #060810;          /* Deepest background */
  --bg2: #0c0f1a;         /* Secondary background */
  --bg3: #111520;         /* Tertiary background */
  --cyan: #00e5ff;        /* Primary accent */
  --magenta: #ff2d78;     /* Secondary accent / errors / tension */
  --green: #00ff9f;       /* Success / fixed / completed */
  --yellow: #ffe600;      /* Warning / quiz / attention */
  --text: #e8eaf6;        /* Primary text */
  --muted: #5a6080;       /* Muted text / labels */
  --card: rgba(10,13,28,0.75);     /* Card background */
  --border: rgba(0,229,255,0.15);  /* Subtle borders */
}
```

### Accent Color Usage Rules

| Color     | Hex       | Usage                                                    |
|-----------|-----------|----------------------------------------------------------|
| Cyan      | #00e5ff   | Primary accent. Chapter tags, active states, glows, progress, links |
| Magenta   | #ff2d78   | Error states, tension, warnings, the "problem" side      |
| Green     | #00ff9f   | Success, fixed, completed, positive outcomes              |
| Yellow    | #ffe600   | Quiz badges, attention callouts, highlights               |

---

## Typography

### Font Stack (Google Fonts import)

```css
@import url('https://fonts.googleapis.com/css2?family=Space+Mono:ital,wght@0,400;0,700;1,400&family=Bebas+Neue&family=DM+Sans:wght@300;400;500&display=swap');
```

### Font Roles

| Font          | Role           | Usage                                          |
|---------------|----------------|-------------------------------------------------|
| Bebas Neue    | Display        | All large headlines, section titles, counters    |
| Space Mono    | Technical      | Chapter tags, labels, badges, code, stats, tooltips |
| DM Sans       | Body           | All body text, descriptions, quiz options        |

### Typography Specifications

```css
/* Hero title */
.hero-title {
  font-family: 'Bebas Neue', sans-serif;
  font-size: clamp(60px, 11vw, 150px);
  line-height: 0.88;
  letter-spacing: 3px;
  text-shadow: 0 0 80px rgba(0,229,255,0.15);
}

/* Section title */
.section-title {
  font-family: 'Bebas Neue', sans-serif;
  font-size: clamp(44px, 6.5vw, 86px);
  line-height: 0.93;
  margin-bottom: 24px;
  text-shadow: 0 2px 40px rgba(0,0,0,0.8);
}

/* Chapter tag */
.chapter-tag {
  font-family: 'Space Mono', monospace;
  font-size: 10px;
  letter-spacing: 4px;
  color: var(--cyan);
  text-transform: uppercase;
}

/* Body text */
.section-body {
  font-size: 16.5px;
  line-height: 1.82;
  color: rgba(180,192,230,0.85);
  max-width: 500px;
  font-weight: 300;
}

/* Hero label */
.hero-label {
  font-family: 'Space Mono', monospace;
  font-size: 10px;
  letter-spacing: 5px;
  color: var(--cyan);
  text-transform: uppercase;
}

/* Hero subtitle */
.hero-sub {
  font-size: 18px;
  color: rgba(200,210,240,0.75);
  max-width: 560px;
  line-height: 1.75;
  font-weight: 300;
}
```

---

## Component Library

### Glassmorphism Card

```css
.glass-panel {
  background: rgba(6,8,20,0.6);
  backdrop-filter: blur(18px);
  -webkit-backdrop-filter: blur(18px);
  border: 1px solid rgba(0,229,255,0.1);
  border-radius: 16px;
  padding: 40px 44px;
  box-shadow:
    0 0 0 1px rgba(255,255,255,0.03) inset,
    0 24px 60px rgba(0,0,0,0.5);
}
```

### Stat Card

```css
.stat-card {
  background: rgba(10,13,28,0.7);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(0,229,255,0.12);
  border-radius: 10px;
  padding: 14px 18px;
  transition: border-color 0.3s;
}
.stat-card:hover { border-color: rgba(0,229,255,0.4); }
.stat-num {
  font-family: 'Bebas Neue', sans-serif;
  font-size: 34px;
  color: var(--cyan);
  line-height: 1;
}
.stat-label {
  font-family: 'Space Mono', monospace;
  font-size: 8px;
  color: var(--muted);
  letter-spacing: 2px;
  text-transform: uppercase;
  margin-top: 4px;
}
```

### Stats Grid

```css
.stats-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-top: 32px;
}
```

### Badge

```css
.badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: 3px;
  padding: 6px 14px;
  border-radius: 20px;
  text-transform: uppercase;
}

/* Variants */
.badge-cyan {
  background: rgba(0,229,255,0.07);
  border: 1px solid rgba(0,229,255,0.2);
  color: var(--cyan);
}
.badge-magenta {
  background: rgba(255,45,120,0.12);
  border: 1px solid rgba(255,45,120,0.28);
  color: var(--magenta);
}
.badge-yellow {
  background: rgba(255,230,0,0.07);
  border: 1px solid rgba(255,230,0,0.2);
  color: var(--yellow);
}
.badge-green {
  background: rgba(0,255,159,0.1);
  border: 1px solid rgba(0,255,159,0.3);
  color: var(--green);
}
```

### Button (Primary)

```css
.btn-primary {
  padding: 13px 32px;
  background: linear-gradient(135deg, var(--cyan), #0077ee);
  border: none;
  color: #000;
  font-family: 'Space Mono', monospace;
  font-size: 11px;
  letter-spacing: 3px;
  text-transform: uppercase;
  cursor: pointer;
  border-radius: 7px;
  font-weight: 700;
  transition: all 0.3s;
}
.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 32px rgba(0,229,255,0.3);
}
```

### Button (Ghost/Outline)

```css
.btn-ghost {
  padding: 14px;
  background: transparent;
  border: 1px solid var(--cyan);
  color: var(--cyan);
  font-family: 'Space Mono', monospace;
  font-size: 11px;
  letter-spacing: 3px;
  text-transform: uppercase;
  cursor: pointer;
  border-radius: 8px;
  transition: all 0.3s;
  backdrop-filter: blur(10px);
}
.btn-ghost:hover:not(:disabled) {
  background: rgba(0,229,255,0.07);
  box-shadow: 0 0 24px rgba(0,229,255,0.2);
}
```

### Chapter Chip (Outro)

```css
.coming-chip {
  background: rgba(10,13,28,0.7);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(0,229,255,0.1);
  border-radius: 6px;
  padding: 8px 16px;
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  letter-spacing: 2px;
  color: var(--muted);
  text-transform: uppercase;
}
.coming-chip.active {
  border-color: rgba(0,229,255,0.35);
  color: var(--cyan);
  background: rgba(0,229,255,0.05);
}
```

### Progress Track

```css
.progress-track {
  flex: 1; height: 3px;
  background: rgba(255,255,255,0.05);
  border-radius: 2px;
  overflow: hidden;
}
.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--cyan), var(--green));
  width: 0%;
  transition: width 0.8s cubic-bezier(.4,0,.2,1);
  box-shadow: 0 0 8px var(--cyan);
}
```

### Toolbar (Table/Code Header)

```css
.toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: rgba(6,8,18,0.85);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(0,229,255,0.12);
  border-bottom: none;
  border-radius: 10px 10px 0 0;
  padding: 12px 20px;
}
.toolbar-title {
  font-family: 'Space Mono', monospace;
  font-size: 10px;
  color: var(--cyan);
  letter-spacing: 2px;
}
```

---

## Animation System

### Reveal on Scroll

```css
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(28px); }
  to   { opacity: 1; transform: translateY(0); }
}

.reveal {
  opacity: 0;
  transform: translateY(36px);
  transition: opacity 0.85s cubic-bezier(.4,0,.2,1),
              transform 0.85s cubic-bezier(.4,0,.2,1);
}
.reveal.visible { opacity: 1; transform: translateY(0); }

/* Staggered delays */
.reveal-delay-1 { transition-delay: 0.1s; }
.reveal-delay-2 { transition-delay: 0.22s; }
.reveal-delay-3 { transition-delay: 0.36s; }
.reveal-delay-4 { transition-delay: 0.52s; }
```

### Hero Animations (staggered fade-in)

```css
.hero-label { opacity: 0; animation: fadeUp 0.8s 0.4s forwards; }
.hero-title { opacity: 0; animation: fadeUp 0.9s 0.6s forwards; }
.hero-sub   { opacity: 0; animation: fadeUp 0.8s 0.9s forwards; }
.hero-scroll { opacity: 0; animation: fadeUp 0.8s 1.3s forwards; }
```

### Scroll Indicator Pulse

```css
.scroll-line {
  width: 1px; height: 52px;
  background: linear-gradient(to bottom, var(--cyan), transparent);
  animation: scrollPulse 2.2s ease-in-out infinite;
}
@keyframes scrollPulse {
  0%, 100% { opacity: 0.35; transform: scaleY(1); }
  50%      { opacity: 1; transform: scaleY(1.15); }
}
```

### Floating Particles

```css
.data-particle {
  position: absolute;
  font-family: 'Space Mono', monospace;
  font-size: 10px;
  color: rgba(0,229,255,0.18);
  pointer-events: none;
  animation: floatParticle linear infinite;
  z-index: 2;
}
@keyframes floatParticle {
  from { transform: translateY(100vh); opacity: 0; }
  8%   { opacity: 1; }
  92%  { opacity: 0.6; }
  to   { transform: translateY(-80px); opacity: 0; }
}
```

### Code Grid Drift (Hero)

```css
.hero-grid {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(0,229,255,0.025) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0,229,255,0.025) 1px, transparent 1px);
  background-size: 44px 44px;
  animation: gridDrift 25s linear infinite;
  z-index: 2;
  pointer-events: none;
}
@keyframes gridDrift {
  from { transform: translateY(0); }
  to   { transform: translateY(44px); }
}
```

### CRT Scanlines

```css
body::after {
  content: '';
  position: fixed;
  inset: 0;
  background: repeating-linear-gradient(
    0deg, transparent, transparent 2px,
    rgba(0,0,0,0.012) 2px, rgba(0,0,0,0.012) 4px
  );
  pointer-events: none;
  z-index: 9000;
}
```

---

## Global UI Elements

### Custom Cursor

```css
.cursor {
  width: 10px; height: 10px;
  background: var(--cyan);
  border-radius: 50%;
  position: fixed;
  pointer-events: none;
  z-index: 9999;
  transform: translate(-50%, -50%);
  mix-blend-mode: screen;
}
.cursor-ring {
  width: 34px; height: 34px;
  border: 1px solid rgba(0,229,255,0.45);
  border-radius: 50%;
  position: fixed;
  pointer-events: none;
  z-index: 9998;
  transform: translate(-50%, -50%);
}
```

### Progress Bar

```css
.progress-bar {
  position: fixed;
  top: 0; left: 0;
  height: 2px;
  background: linear-gradient(90deg, var(--cyan), var(--magenta));
  z-index: 1000;
  width: 0%;
  box-shadow: 0 0 10px var(--cyan);
  transition: width 0.1s linear;
}
```

### Navigation Dots

```css
.nav-dots {
  position: fixed;
  right: 26px;
  top: 50%;
  transform: translateY(-50%);
  z-index: 500;
  display: flex;
  flex-direction: column;
  gap: 14px;
}
.nav-dot {
  width: 7px; height: 7px;
  border-radius: 50%;
  background: rgba(255,255,255,0.2);
  cursor: pointer;
  transition: all 0.3s;
  position: relative;
}
.nav-dot.active {
  background: var(--cyan);
  box-shadow: 0 0 8px var(--cyan);
  transform: scale(1.5);
}
.nav-dot::after {
  content: attr(data-label);
  position: absolute;
  right: 18px;
  top: 50%;
  transform: translateY(-50%);
  font-family: 'Space Mono', monospace;
  font-size: 9px;
  color: var(--muted);
  white-space: nowrap;
  opacity: 0;
  transition: opacity 0.2s;
  letter-spacing: 1px;
}
.nav-dot:hover::after, .nav-dot.active::after {
  opacity: 1;
  color: var(--cyan);
}
```

### Tooltip

```css
.tooltip {
  position: fixed;
  background: rgba(6,9,20,0.95);
  backdrop-filter: blur(14px);
  border: 1px solid var(--cyan);
  border-radius: 8px;
  padding: 9px 13px;
  font-family: 'Space Mono', monospace;
  font-size: 10px;
  color: var(--cyan);
  pointer-events: none;
  z-index: 5000;
  opacity: 0;
  transition: opacity 0.2s;
  max-width: 220px;
  line-height: 1.6;
}
.tooltip.show { opacity: 1; }
```

---

## Alternative Style Variants

When the user chooses a different visual style in Phase 3, adjust the CSS variables:

### B) Clean & Minimal
```css
:root {
  --bg: #f8f9fa;
  --bg2: #ffffff;
  --bg3: #edf0f5;
  --cyan: #2563eb;
  --magenta: #dc2626;
  --green: #16a34a;
  --yellow: #ca8a04;
  --text: #1e293b;
  --muted: #94a3b8;
  --card: rgba(255,255,255,0.85);
  --border: rgba(37,99,235,0.15);
}
/* Remove CRT scanlines, adjust overlays for light backgrounds */
```

### C) Bold & Creative
```css
:root {
  --bg: #0f0a1a;
  --bg2: #1a1028;
  --bg3: #251838;
  --cyan: #a855f7;      /* Purple primary */
  --magenta: #f43f5e;
  --green: #34d399;
  --yellow: #fbbf24;
  --text: #f1f5f9;
  --muted: #7c6f99;
  --card: rgba(15,10,26,0.75);
  --border: rgba(168,85,247,0.15);
}
```

### D) Corporate & Polished
```css
:root {
  --bg: #0a1628;
  --bg2: #0f1f38;
  --bg3: #152847;
  --cyan: #3b82f6;
  --magenta: #ef4444;
  --green: #22c55e;
  --yellow: #eab308;
  --text: #e2e8f0;
  --muted: #64748b;
  --card: rgba(10,22,40,0.75);
  --border: rgba(59,130,246,0.15);
}
```
