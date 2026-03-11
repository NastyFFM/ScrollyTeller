# CREATIVE TECHNOLOGY — SCROLLYTELLING BACKGROUND IMAGES
## Text-to-Image Prompts · 5 Scenes
### Format: 1920 x 1080 px (16:9 HD) · Landscape

---

## GLOBAL STYLE DIRECTION

**Style: Bold & Creative**
- **Palette:** Deep plum-black backgrounds (#0f0a1a) with purple-violet mid-tones (#1a1028, #251838)
- **Primary accent light:** Vivid purple (#a855f7) as the dominant glow/light source
- **Secondary accent:** Rose-red (#f43f5e) used sparingly for tension and contrast
- **Tertiary:** Emerald green (#34d399) for success moments
- **Mood:** Cinematic, bold, expressive — where technology meets art

---

## SCENE 01 · HERO
### Filename: `bg_01_hero.jpg` / `bg_01_hero.mp4`

**Full prompt:**
```
Cinematic wide angle shot of an enormous dark interactive installation space, a gigantic LED wall displaying abstract generative art casting vivid purple light across polished concrete floors, volumetric violet light beams cutting through atmospheric haze, floating holographic UI elements and sensor grids visible in the air, depth sensors and cameras mounted on industrial rigs pointing toward the LED wall, dark atmospheric warehouse-like space with subtle bokeh light particles drifting upward, photorealistic, cinematic color grading, anamorphic lens flares, ultra high detail, 8K, shot on RED camera, dramatic side lighting from the purple LED wall, deep blacks, no text, no logos, depth of field, moody ambience --ar 16:9
```

**Overlay applied in code:**
Dark radial vignette — bright center, very dark edges
```css
background: radial-gradient(ellipse 80% 80% at 50% 60%,
  rgba(15,10,26,0.4) 0%,
  rgba(15,10,26,0.72) 55%,
  rgba(10,6,18,0.94) 100%);
```
**Parallax:** 0.3x speed

---

## SCENE 02 · CHAPTER 1 — THE CREATIVE SESSION
### Filename: `bg_02_creative_session.jpg` / `bg_02_creative_session.mp4`

**Full prompt:**
```
Abstract macro photography visualization of creative brainstorming translated into technology, glowing purple neural pathways merging with vibrant geometric wireframe prototypes and holographic UI mockups, thin luminous violet fiber-optic lines connecting floating concept sketches to circuit-like structures, scattered light particles and lens flares where ideas become code, extreme depth of field with the background fading into soft warm bokeh, the composition has a strong right-side focal point leaving the left third darker for text, cinematic and moody, no text, no icons, photorealistic render, ultra sharp in center soft edges, 8K, dark plum-black background #0f0a1a --ar 16:9
```

**Overlay applied in code:**
Left-dark horizontal gradient — text sits on left, interactive element on right
```css
background: linear-gradient(105deg,
  rgba(15,10,26,0.88) 0%,
  rgba(15,10,26,0.72) 45%,
  rgba(15,10,26,0.35) 100%);
```
**Parallax:** 0.25x speed

---

## SCENE 03 · CHAPTER 2 — EVERYTHING IS DOWN
### Filename: `bg_03_system_down.jpg` / `bg_03_system_down.mp4`

**Full prompt:**
```
Split-world cinematic concept photograph: the left half of the frame shows a chaotic tangle of glowing rose-red error signals, broken network diagrams, flickering server rack lights, corrupted data streams and warning symbols in hot magenta-red tones — the right half gradually transitions into orderly flowing clean purple data streams, healthy network topology with smooth glowing connections, stable pulsing server indicators in calm violet tones, both sides blend in the center through a dramatic transition zone of dissolving particles, deep plum-black background, the contrast between system failure and system recovery is the core visual tension, abstract digital art style meets fine art photography, moody and dramatic, cinematic depth of field, no text, no people, ultra detailed, 8K --ar 16:9
```

**Overlay applied in code:**
Strong center vignette with warm magenta tint
```css
background: radial-gradient(ellipse 100% 70% at 50% 50%,
  rgba(40,10,24,0.4) 0%,
  rgba(15,8,18,0.82) 100%);
```
**Parallax:** 0.25x speed

---

## SCENE 04 · QUIZ — THE KADEWE CHALLENGE
### Filename: `bg_04_quiz.jpg` / `bg_04_quiz.mp4`

**Full prompt:**
```
Close-up cinematic photograph of a translucent crystalline decision tree rendered in luminous violet and deep indigo tones, floating in a dark void, intricate branching pathways representing spatial sensor networks and interaction zones, tiny pulses of white and purple light traveling along the pathways like data flowing through a reactive installation, subtle rose-red glow emanating from decision nodes, geometric patterns suggesting floor plans and sensor grids overlaid in ghostly transparency, extremely dark background, slightly right-of-center composition leaving space for text on the left, photorealistic CGI render, cinematic, 8K, dramatic volumetric lighting from below, no text, no labels --ar 16:9
```

**Overlay applied in code:**
Near-opaque dark — maximum legibility for quiz text
```css
background: radial-gradient(ellipse 60% 60% at 50% 50%,
  rgba(20,10,40,0.5) 0%,
  rgba(12,8,22,0.88) 100%);
```
**Parallax:** 0.2x speed

---

## SCENE 05 · OUTRO — WHAT'S NEXT
### Filename: `bg_05_outro.jpg` / `bg_05_outro.mp4`

**Full prompt:**
```
Wide cinematic landscape photograph of an infinite dark installation corridor stretching to a vanishing point, a brilliant purple-violet aurora-like light erupting from the horizon, two parallel lines of interactive LED installations flanking the corridor like an art gallery of the future, floating holographic prototypes and sensor arrays dissolving into luminous purple dust as they recede into the distance, subtle trails of data particles flowing toward the vanishing point, the composition creates a powerful sense of infinite creative possibility and technological wonder, cinematic, epic scale, ultra wide angle, shot on IMAX camera, 8K, no people, no text, deep blacks, dreamlike and futuristic, bold and expressive --ar 16:9
```

**Overlay applied in code:**
Bottom-up dark fade — text in lower half, horizon open
```css
background: linear-gradient(to top,
  rgba(15,10,26,0.96) 0%,
  rgba(15,10,26,0.65) 50%,
  rgba(15,10,26,0.4) 100%);
```
**Parallax:** 0.25x speed

---

## HOW TO USE

1. **Generate images** using Midjourney v6 (append `--ar 16:9`), Stable Diffusion XL, or Adobe Firefly
2. **Name files** exactly as specified: `bg_01_hero.jpg` through `bg_05_outro.jpg`
3. **Place files** in the same folder as `Index.html`: `projects/CreativeTechnology/`
4. **For video loops:** Use Runway Gen-3 or Sora to convert the best image into an 8-second seamless loop
5. **Video format:** MP4 (H.264), 1920x1080, name as `.mp4` instead of `.jpg`
6. The HTML file will automatically pick up the videos via the crossfade loop engine

**Tip:** Run each prompt 3-4 times to get variations, then pick the one with the best text-legibility in the overlay zone (left/center area).
