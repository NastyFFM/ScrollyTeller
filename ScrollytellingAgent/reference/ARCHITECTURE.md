# Technical Architecture Reference

This document describes the complete technical architecture of a Cheil Germany scrollytelling website. Every website follows this exact structure. Adapt the content but never the architecture.

---

## File Structure

```
projects/[DepartmentName]/
├── Index.html              # Single-file application (all CSS + JS embedded)
├── bg_01_hero.mp4          # 8-second looping video backgrounds
├── bg_02_[chapter1].mp4    # (added after initial build)
├── bg_03_[chapter2].mp4
├── bg_04_quiz.mp4
├── bg_05_outro.mp4
└── IMAGE_PROMPTS.md        # AI generation prompts for the backgrounds
```

---

## HTML Document Structure

```html
<!DOCTYPE html>
<html lang="en">  <!-- or lang="de" for German -->
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Title] — Cheil Germany</title>
  <style>
    /* ALL CSS EMBEDDED HERE — see DESIGN_SYSTEM.md for details */
  </style>
</head>
<body>

  <!-- Global UI elements -->
  <div class="cursor" id="cursor"></div>
  <div class="cursor-ring" id="cursorRing"></div>
  <div class="progress-bar" id="progressBar"></div>
  <div class="tooltip" id="tooltip"></div>

  <!-- Navigation dots -->
  <nav class="nav-dots" id="navDots">
    <div class="nav-dot active" data-target="hero" data-label="Intro"></div>
    <div class="nav-dot" data-target="chapter1" data-label="[Chapter 1 Name]"></div>
    <div class="nav-dot" data-target="chapter2" data-label="[Chapter 2 Name]"></div>
    <div class="nav-dot" data-target="quiz" data-label="Quiz"></div>
    <div class="nav-dot" data-target="outro" data-label="What's Next"></div>
  </nav>

  <!-- HERO SECTION -->
  <section id="hero" class="scene-wrap">
    <!-- Scene background system -->
    <div class="scene-bg" id="bg-hero" style="background:none; overflow:hidden;">
      <video class="xfade-video" id="xfade-a" autoplay muted playsinline>
        <source src="bg_01_hero.mp4" type="video/mp4">
      </video>
      <video class="xfade-video" id="xfade-b" muted playsinline style="opacity:0;">
        <source src="bg_01_hero.mp4" type="video/mp4">
      </video>
    </div>
    <div class="scene-overlay"></div>
    <div class="hero-grid"></div>
    <div class="scene-fade-bottom"></div>
    <div id="particles"></div>
    <div class="scene-content">
      <!-- Hero content -->
    </div>
  </section>

  <!-- CHAPTER SECTIONS — repeat pattern -->
  <section id="chapter1" class="scene-wrap">
    <div class="scene-bg" id="bg-ch1" style="background:none; overflow:hidden;">
      <video class="xfade-video" id="xfade-c" autoplay muted playsinline>
        <source src="bg_02_[name].mp4" type="video/mp4">
      </video>
      <video class="xfade-video" id="xfade-d" muted playsinline style="opacity:0;">
        <source src="bg_02_[name].mp4" type="video/mp4">
      </video>
    </div>
    <div class="scene-overlay"></div>
    <div class="scene-fade-top"></div>
    <div class="scene-fade-bottom"></div>
    <div class="scene-content">
      <!-- Chapter content + interactive element -->
    </div>
  </section>

  <!-- QUIZ SECTION -->
  <section id="quiz" class="scene-wrap">
    <!-- Same scene-bg pattern -->
    <div class="scene-content quiz-container">
      <!-- Quiz content -->
    </div>
  </section>

  <!-- OUTRO SECTION -->
  <section id="outro" class="scene-wrap">
    <!-- Same scene-bg pattern -->
    <div class="scene-content">
      <!-- Outro content with chapter chips -->
    </div>
  </section>

  <script>
    /* ALL JS EMBEDDED HERE */
  </script>
</body>
</html>
```

---

## Scene Background System

Every section uses a layered background system:

```
┌─────────────────────────────┐
│  .scene-content (z-index:3) │  ← Text, interactive elements
│  .scene-fade-top (z-index:2)│  ← Gradient mask for transitions
│  .scene-fade-bottom (z:2)   │  ← Gradient mask for transitions
│  .scene-overlay (z-index:1) │  ← Dark gradient for text legibility
│  .scene-bg (z-index:0)      │  ← Video/image background
│  <section> .scene-wrap      │  ← Container with overflow:hidden
└─────────────────────────────┘
```

### CSS for scene background system:

```css
.scene-wrap {
  position: relative;
  overflow: hidden;
}

.scene-bg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  will-change: transform;
  transition: transform 0.05s linear;
}

.scene-overlay {
  position: absolute;
  inset: 0;
  z-index: 1;
}

.scene-fade-bottom {
  position: absolute;
  bottom: 0; left: 0; right: 0;
  height: 220px;
  background: linear-gradient(to bottom, transparent, var(--bg));
  z-index: 2;
  pointer-events: none;
}

.scene-fade-top {
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 120px;
  background: linear-gradient(to top, transparent, var(--bg));
  z-index: 2;
  pointer-events: none;
}

.scene-content {
  position: relative;
  z-index: 3;
}
```

### Overlay variations per section type:

```css
/* Hero: radial vignette, bright center */
#hero .scene-overlay {
  background: radial-gradient(ellipse 80% 80% at 50% 60%,
    rgba(0,8,20,0.45) 0%,
    rgba(4,6,16,0.75) 55%,
    rgba(2,4,12,0.94) 100%);
}

/* Chapter with text on left: horizontal gradient, left darker */
#chapter1 .scene-overlay {
  background: linear-gradient(105deg,
    rgba(4,6,18,0.88) 0%,
    rgba(4,6,18,0.72) 45%,
    rgba(4,6,18,0.35) 100%);
}

/* Chapter with centered content: strong center vignette */
#chapter2 .scene-overlay {
  background: radial-gradient(ellipse 100% 70% at 50% 50%,
    rgba(30,4,18,0.4) 0%,
    rgba(8,4,14,0.82) 100%);
}

/* Quiz: near-opaque for maximum legibility */
#quiz .scene-overlay {
  background: radial-gradient(ellipse 60% 60% at 50% 50%,
    rgba(0,20,40,0.5) 0%,
    rgba(4,6,16,0.88) 100%);
}

/* Outro: bottom-heavy dark */
#outro .scene-overlay {
  background: linear-gradient(to top,
    rgba(6,8,16,0.96) 0%,
    rgba(6,8,16,0.65) 50%,
    rgba(6,8,16,0.4) 100%);
}
```

---

## Video Crossfade Loop Engine

Creates seamless infinite loops from 8-second MP4 files. Two identical videos stacked — at 7.5s, Video B starts from 0 and fades in while A fades out. Roles swap endlessly.

```css
.xfade-video {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: opacity 0.5s ease-in-out;
  will-change: opacity;
}
```

```javascript
function initCrossfade(idA, idB, fadeDur = 0.5) {
  const a = document.getElementById(idA);
  const b = document.getElementById(idB);
  if (!a || !b) return;

  let active = a, standby = b;
  let fading = false;

  function scheduleNext(vid) {
    const checkInterval = setInterval(() => {
      if (!vid.duration || isNaN(vid.duration)) return;
      const remaining = vid.duration - vid.currentTime;
      if (remaining <= fadeDur + 0.05 && !fading) {
        fading = true;
        clearInterval(checkInterval);
        standby.currentTime = 0;
        standby.play().catch(() => {});
        standby.style.opacity = '1';
        active.style.opacity = '0';
        setTimeout(() => {
          active.pause();
          active.currentTime = 0;
          active.style.opacity = '0';
          const tmp = active;
          active = standby;
          standby = tmp;
          fading = false;
          scheduleNext(active);
        }, fadeDur * 1000 + 50);
      }
    }, 80);
  }

  a.addEventListener('loadedmetadata', () => {
    a.play().catch(() => {});
    scheduleNext(a);
  }, { once: true });

  if (a.readyState >= 1) {
    a.play().catch(() => {});
    scheduleNext(a);
  }
}

// Initialize for each section — use sequential letter pairs
initCrossfade('xfade-a', 'xfade-b');  // Hero
initCrossfade('xfade-c', 'xfade-d');  // Chapter 1
initCrossfade('xfade-e', 'xfade-f');  // Chapter 2
initCrossfade('xfade-g', 'xfade-h');  // Quiz
initCrossfade('xfade-i', 'xfade-j');  // Outro
```

---

## Core JavaScript Systems

### Custom Cursor

```javascript
const cursor = document.getElementById('cursor');
const ring = document.getElementById('cursorRing');
let mx = 0, my = 0, rx = 0, ry = 0;

document.addEventListener('mousemove', e => {
  mx = e.clientX; my = e.clientY;
  cursor.style.left = mx + 'px';
  cursor.style.top = my + 'px';
});

(function animRing() {
  rx += (mx - rx) * 0.11;
  ry += (my - ry) * 0.11;
  ring.style.left = rx + 'px';
  ring.style.top = ry + 'px';
  requestAnimationFrame(animRing);
})();
```

### Floating Particles (Hero)

```javascript
// ADAPT THESE WORDS to the profession:
const words = ['TERM1', 'TERM2', 'TERM3', '...']; // profession-specific jargon
const pCont = document.getElementById('particles');

function spawnP() {
  const el = document.createElement('div');
  el.className = 'data-particle';
  el.textContent = words[Math.floor(Math.random() * words.length)];
  el.style.cssText = `left:${Math.random()*100}vw; animation-duration:${9+Math.random()*14}s; animation-delay:${Math.random()*3}s; z-index:2; position:absolute;`;
  pCont.appendChild(el);
  setTimeout(() => el.remove(), 26000);
}
setInterval(spawnP, 700);
for (let i = 0; i < 10; i++) spawnP();
```

### Parallax Engine

```javascript
const parallaxItems = [
  { el: document.getElementById('bg-hero'),  speed: 0.3  },
  { el: document.getElementById('bg-ch1'),   speed: 0.25 },
  { el: document.getElementById('bg-ch2'),   speed: 0.25 },
  { el: document.getElementById('bg-quiz'),  speed: 0.2  },
  { el: document.getElementById('bg-outro'), speed: 0.25 },
];

function updateParallax() {
  parallaxItems.forEach(({ el, speed }) => {
    const rect = el.parentElement.getBoundingClientRect();
    const offset = -rect.top * speed;
    el.style.transform = `translateY(${offset}px) scale(1.08)`;
  });
}
```

### Scroll Handler (Progress Bar + Navigation + Reveals + Counters)

```javascript
const sections = ['hero', 'chapter1', 'chapter2', 'quiz', 'outro'];
const dots = document.querySelectorAll('.nav-dot');

dots.forEach(dot => dot.addEventListener('click', () => {
  document.getElementById(dot.dataset.target).scrollIntoView({ behavior: 'smooth' });
}));

window.addEventListener('scroll', () => {
  // Progress bar
  const scrolled = window.scrollY;
  const total = document.body.scrollHeight - window.innerHeight;
  document.getElementById('progressBar').style.width = (scrolled / total * 100) + '%';

  // Active nav dot
  sections.forEach((id, i) => {
    const el = document.getElementById(id);
    const rect = el.getBoundingClientRect();
    if (rect.top <= window.innerHeight * 0.45 && rect.bottom >= window.innerHeight * 0.45) {
      dots.forEach(d => d.classList.remove('active'));
      dots[i].classList.add('active');
    }
  });

  // Scroll-triggered reveals
  document.querySelectorAll('.reveal:not(.visible)').forEach(el => {
    if (el.getBoundingClientRect().top < window.innerHeight * 0.84) {
      el.classList.add('visible');
    }
  });

  // Parallax
  updateParallax();

  // Counter animations (trigger once per chapter)
  // Add chapter-specific counter triggers here

}, { passive: true });

// Initial check on load
setTimeout(() => {
  document.querySelectorAll('.reveal').forEach(el => {
    if (el.getBoundingClientRect().top < window.innerHeight * 0.84) el.classList.add('visible');
  });
  updateParallax();
}, 100);
```

### Counter Animation

```javascript
function animCounter(id, from, to, dur, fmt) {
  const el = document.getElementById(id);
  const start = performance.now();
  (function update(now) {
    const t = Math.min((now - start) / dur, 1);
    const ease = 1 - Math.pow(1 - t, 3);
    el.textContent = fmt(Math.round(from + (to - from) * ease));
    if (t < 1) requestAnimationFrame(update);
  })(performance.now());
}

// Usage: animCounter('counter1', 0, 850000, 1900, v => v.toLocaleString());
```

### Tooltip System

```javascript
const tooltip = document.getElementById('tooltip');
document.querySelectorAll('[data-tip]').forEach(el => {
  el.addEventListener('mouseenter', e => {
    tooltip.textContent = e.currentTarget.dataset.tip;
    tooltip.classList.add('show');
  });
  el.addEventListener('mousemove', e => {
    tooltip.style.left = (e.clientX + 18) + 'px';
    tooltip.style.top = (e.clientY - 8) + 'px';
  });
  el.addEventListener('mouseleave', () => tooltip.classList.remove('show'));
});
```

### Quiz System

```javascript
function answerQuiz(btn, correct) {
  document.querySelectorAll('.quiz-option').forEach(o => o.classList.add('answered'));
  if (correct) {
    btn.classList.add('correct');
    document.getElementById('feedbackCorrect').classList.add('show');
  } else {
    btn.classList.add('wrong');
    document.getElementById('feedbackWrong').classList.add('show');
    // Highlight the correct answer (update index to match correct option position)
    document.querySelectorAll('.quiz-option')[CORRECT_INDEX].classList.add('correct');
  }
  document.getElementById('quizNext').classList.add('show');
}

function scrollToOutro() {
  document.getElementById('outro').scrollIntoView({ behavior: 'smooth' });
}
```

---

## Section Layout Patterns

### Hero Layout (centered, full-screen)
```css
#hero {
  flex-direction: column;
  text-align: center;
}
```

### Two-Column Layout (text left, interactive right)
```css
.ch-layout {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  max-width: 1100px;
  width: 100%;
  align-items: center;
}
```

### Centered Content Layout (header + wide element below)
```css
.ch-header {
  text-align: center;
  max-width: 700px;
}
/* Content section uses flex column with gap */
```

### Quiz Layout (single column, centered)
```css
#quiz { flex-direction: column; }
.quiz-container { max-width: 740px; width: 100%; }
```

### Outro Layout (centered, full-screen)
```css
#outro {
  flex-direction: column;
  text-align: center;
}
```

---

## Responsive Breakpoints

```css
@media (max-width: 768px) {
  .ch-layout { grid-template-columns: 1fr; gap: 40px; }
  .nav-dots { display: none; }
  body { cursor: auto; }
  .cursor, .cursor-ring { display: none; }
  /* Adjust interactive element heights for mobile */
}
```

---

## Performance Considerations

- Use `passive: true` on scroll event listeners
- Use `will-change: transform` on parallax elements
- Use `will-change: opacity` on crossfade videos
- Use `requestAnimationFrame` for cursor and counter animations
- Limit particle spawn rate (700ms interval)
- Auto-remove particles after 26 seconds
- Use CSS transitions instead of JS animations where possible
