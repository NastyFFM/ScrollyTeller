# 🎬 CHEIL GERMANY — SCROLLYTELLING BACKGROUND IMAGES
## Text-to-Image Prompts · 5 Scenes
### Format: 1920 × 1080 px (16:9 HD) · Landscape

---

## GLOBAL STYLE DIRECTION
All 5 images share the same visual DNA:
- **Palette:** Near-black backgrounds (#04060e) with deep navy and dark teal mid-tones
- **Accent light:** Electric cyan (#00e5ff) as the primary glow/light source
- **Secondary accent:** Hot magenta (#ff2d78) used sparingly as a contrast pop
- **Mood:** Cinematic, atmospheric, slightly futuristic — like a film noir set in a data center
- **Composition:** Always leave the **center and left third** slightly darker/emptier for text overlay
- **Depth:** Strong foreground-to-background depth, bokeh or motion blur in background elements
- **NO:** People's faces, logos, readable text, stock-photo clichés, white backgrounds, bright offices

---

## SCENE 01 · HERO
### Filename: `bg_01_hero.jpg`

**Full prompt:**
```
Cinematic wide angle shot of a lone figure silhouetted from behind sitting at an enormous curved ultrawide monitor setup in a pitch dark room, the screens casting electric cyan and blue light across their body and the surrounding space, multiple floating holographic data streams and glowing charts dissolve into the air around them, dark atmospheric room with subtle bokeh light particles drifting upward, the floor reflects the screen glow, neon cyan accent lighting on the edges of desks and server racks barely visible in the shadows, photorealistic, cinematic color grading, anamorphic lens flares, ultra high detail, 8K, shot on RED camera, dramatic side lighting, deep blacks, no text, no logos, depth of field, moody ambience
```

**Overlay applied in code:** Dark radial vignette — bright center, very dark edges
**Parallax:** 0.3x speed (strongest movement — hero is the most dramatic)

---

## SCENE 02 · DATA COLLECTION
### Filename: `bg_02_collection.jpg`

**Full prompt:**
```
Abstract macro photography style visualization of a dense glowing network of interconnected nodes and data streams, thin luminous cyan fiber-optic lines converging toward a bright central point, the network extends infinitely into deep dark navy blue space, subtle magenta and electric blue secondary nodes scattered throughout, light particles flow along the connection lines like data pulses, extreme depth of field with the background fading into soft bokeh, the composition has a strong right-side focal point leaving the left third darker for text, cinematic and moody, no text, no icons, photorealistic render, ultra sharp in center soft edges, 8K, studio lighting simulation, dark background #040810
```

**Overlay applied in code:** Left-dark horizontal gradient — text sits on left, visual detail on right
**Parallax:** 0.25x speed

---

## SCENE 03 · DATA CLEANING
### Filename: `bg_03_cleaning.jpg`

**Full prompt:**
```
Split-world cinematic concept photograph: the left half of the frame shows a chaotic tangle of glowing red-magenta data cables, corrupted neon wire meshes, overlapping broken grids and scrambled light patterns — the right half gradually transitions into perfectly ordered, clean electric cyan parallel lines and smooth flowing light streams, both sides blend in the center through a dramatic transition zone, deep black background, the contrast between chaos magenta and order cyan is the core visual tension, abstract digital art style meets fine art photography, moody and dramatic, cinematic depth of field, no text, no people, ultra detailed, photorealistic CGI render, 8K
```

**Overlay applied in code:** Strong center vignette with magenta tint — keeps table readable
**Parallax:** 0.25x speed

---

## SCENE 04 · QUIZ / KNOWLEDGE CHECK
### Filename: `bg_04_quiz.jpg`

**Full prompt:**
```
Close-up cinematic photograph of a glowing human brain or abstract neural network rendered in translucent electric cyan and deep blue tones, floating in a dark void, intricate dendrite-like connections branching outward and dissolving into soft bokeh light particles, tiny pulses of light travel along the neural pathways like electricity, subtle magenta glow emanates from the deepest core, the entire scene feels like a thought forming, extremely dark background nearly black, the brain form is centered but slightly right-of-center, leaving space for text on the left, photorealistic CGI render, cinematic, medical visualization meets cyberpunk aesthetics, 8K, dramatic volumetric lighting, no text, no labels
```

**Overlay applied in code:** Near-opaque dark overlay — maximum legibility for quiz text
**Parallax:** 0.2x speed (subtle — keeps quiz focused on content)

---

## SCENE 05 · OUTRO / WHAT'S NEXT
### Filename: `bg_05_outro.jpg`

**Full prompt:**
```
Wide cinematic landscape photograph of an abstract infinite data horizon: a vast dark plain stretches to a distant vanishing point where an enormous beam of electric cyan light erupts vertically from the horizon like a lighthouse signal piercing a night sky full of soft floating data particles and luminous dust, the sky transitions from deep navy at the top to near-black at the bottom, two symmetrical streams of glowing light flow from the foreground toward the horizon like roads made of data, magenta aurora-like light subtly traces the upper atmosphere, the composition creates a powerful sense of journey and possibility, cinematic, epic scale, ultra wide angle, shot on IMAX camera, 8K, no people, no text, deep blacks, dreamlike and futuristic
```

**Overlay applied in code:** Bottom-up dark fade — text sits in the lower half, sky is open
**Parallax:** 0.25x speed

---

## HOW TO SWAP IN IMAGES
Once you have the images generated, place them in the same folder as the HTML file and they will automatically load. The CSS already has the filenames mapped:

```css
#hero     .scene-bg  → bg_01_hero.jpg
#chapter1 .scene-bg  → bg_02_collection.jpg
#chapter2 .scene-bg  → bg_03_cleaning.jpg
#quiz     .scene-bg  → bg_04_quiz.jpg
#outro    .scene-bg  → bg_05_outro.jpg
```

---

## HOW TO SWAP IMAGES → VIDEOS (later)
When you have looping video versions, swap each `<div class="scene-bg">` for:

```html
<video class="scene-bg" autoplay muted loop playsinline>
  <source src="bg_01_hero.mp4" type="video/mp4">
</video>
```

The CSS `object-fit: cover` and parallax JS will work identically.
For audio atmosphere: add `volume="0.15"` and remove `muted` (requires user interaction policy check).

---

## RECOMMENDED AI IMAGE TOOLS
- **Midjourney v6** — best for cinematic photorealism and lighting
- **Stable Diffusion XL + Cinematic LoRA** — best control over composition
- **Adobe Firefly** — safe for commercial use, good color grading
- **DALL·E 3** — good for abstract concepts

**Tip:** Run each prompt once, then use **img2img / variations** to get 3–4 options per scene and pick the best-composed one for text legibility.
