# Background Image/Video Prompt System

This document defines how to generate text-to-image AI prompts for each section's cinematic background. Every scrollytelling website gets 5 unique background scenes.

---

## Global Style Direction (Applies to all prompts)

All 5 images/videos share the same visual DNA. Adjust the palette based on the chosen design style:

### Dark & Techy (Default)
- **Palette:** Near-black backgrounds (#04060e) with deep navy and dark teal mid-tones
- **Accent light:** Electric cyan (#00e5ff) as the primary glow/light source
- **Secondary accent:** Hot magenta (#ff2d78) used sparingly as a contrast pop

### General Rules for ALL styles:
- **Mood:** Cinematic, atmospheric, slightly futuristic
- **Composition:** Always leave the **center and left third** slightly darker/emptier for text overlay
- **Depth:** Strong foreground-to-background depth, bokeh or motion blur in background elements
- **NO:** People's faces, logos, readable text, stock-photo cliches, white backgrounds, bright offices
- **Format:** 16:9 HD (1920 x 1080px)
- **Video specs:** 8-second seamless loop when converted to video

---

## Scene Templates

For each section, follow this template to generate the prompt. Replace [BRACKETS] with profession-specific content.

### SCENE 01: HERO

**Purpose:** Dramatic, cinematic opening shot that establishes the profession's world

**Prompt template:**
```
Cinematic wide angle shot of [PROFESSION-SPECIFIC SCENE: describe the core work environment or the most visually dramatic aspect of the job], [PRIMARY_COLOR] light casting across [SURFACES], [ATMOSPHERIC ELEMENTS: particles, volumetric light, reflections], dark atmospheric [ENVIRONMENT] with subtle bokeh light particles drifting [DIRECTION], photorealistic, cinematic color grading, anamorphic lens flares, ultra high detail, 8K, shot on RED camera, dramatic side lighting, deep blacks, no text, no logos, depth of field, moody ambience
```

**Example adaptations:**
- Data Analyst: "lone figure silhouetted at enormous curved ultrawide monitor setup in a pitch dark room, screens casting electric cyan light"
- Creative Designer: "massive design studio with floating holographic artboards and color swatches glowing in the dark, neon light reflections on glass surfaces"
- Media Planner: "vast dark command center with dozens of screens showing media timelines and channel metrics, blue light cascading"
- Social Media: "infinite scrolling feed dissolving into light particles in a dark void, glowing notification icons floating"
- HR: "ethereal dark meeting space with translucent profile silhouettes connected by glowing threads"

**Overlay:** Dark radial vignette — bright center, very dark edges
```css
background: radial-gradient(ellipse 80% 80% at 50% 60%,
  rgba(0,8,20,0.45) 0%,
  rgba(4,6,16,0.75) 55%,
  rgba(2,4,12,0.94) 100%);
```
**Parallax:** 0.3x speed (strongest — hero is the most dramatic)

---

### SCENE 02: CHAPTER 1 (Primary task/skill)

**Purpose:** Visualize the first core skill or task area of the profession

**Prompt template:**
```
Abstract [PHOTOGRAPHIC_STYLE] visualization of [VISUAL METAPHOR FOR THE FIRST CORE TASK], [PRIMARY_COLOR] [LIGHT/GLOW DESCRIPTION], [ABSTRACT ELEMENTS that represent the concept], extreme depth of field with the background fading into soft bokeh, the composition has a strong right-side focal point leaving the left third darker for text, cinematic and moody, no text, no icons, photorealistic render, ultra sharp in center soft edges, 8K, dark background [BG_COLOR]
```

**Example adaptations:**
- Data Analyst: "dense glowing network of interconnected nodes and data streams, thin luminous cyan fiber-optic lines converging toward a bright central point"
- Creative Designer: "explosive burst of color pigments and light fragments forming a spiral, vibrant hues emerging from deep darkness"
- Media Planner: "interconnected constellation of glowing screens and channels floating in dark space, connected by light beams"
- Social Media: "viral cascade of glowing engagement nodes spreading outward in a geometric pattern"

**Overlay:** Left-dark horizontal gradient — text sits on left, visual on right
```css
background: linear-gradient(105deg,
  rgba(4,6,18,0.88) 0%,
  rgba(4,6,18,0.72) 45%,
  rgba(4,6,18,0.35) 100%);
```
**Parallax:** 0.25x speed

---

### SCENE 03: CHAPTER 2 (The "hard" / unglamorous part)

**Purpose:** Visualize the tension between chaos and order, the "unglamorous but essential" part of the job

**Prompt template:**
```
Split-world cinematic concept photograph: the left half of the frame shows [CHAOTIC VERSION: tangled, broken, messy representation of unprocessed work] in [SECONDARY_COLOR] tones — the right half gradually transitions into [ORDERLY VERSION: clean, organized, polished representation of completed work] in [PRIMARY_COLOR], both sides blend in the center through a dramatic transition zone, deep black background, the contrast between chaos and order is the core visual tension, abstract digital art style meets fine art photography, moody and dramatic, cinematic depth of field, no text, no people, ultra detailed, 8K
```

**Example adaptations:**
- Data Analyst: "chaotic tangle of glowing red-magenta data cables and corrupted wire meshes → perfectly ordered clean cyan parallel lines"
- Creative Designer: "scattered broken typography and misaligned grids in chaotic layers → clean aligned golden-ratio composition"
- Media Planner: "overlapping conflicting schedules and scattered channels → harmonized timeline flowing smoothly"
- HR: "jumbled disorganized paperwork and disconnected profiles → structured organized org chart glowing softly"

**Overlay:** Strong center vignette with secondary color tint
```css
background: radial-gradient(ellipse 100% 70% at 50% 50%,
  rgba(30,4,18,0.4) 0%,
  rgba(8,4,14,0.82) 100%);
```
**Parallax:** 0.25x speed

---

### SCENE 04: QUIZ / KNOWLEDGE CHECK

**Purpose:** Represent thinking, cognition, decision-making

**Prompt template:**
```
Close-up cinematic photograph of [THINKING/COGNITION METAPHOR: brain, neural network, puzzle, decision tree, crossroads] rendered in translucent [PRIMARY_COLOR] and deep blue tones, floating in a dark void, intricate [BRANCHING STRUCTURES] dissolving into soft bokeh light particles, tiny pulses of light traveling along pathways, subtle [SECONDARY_COLOR] glow from the core, extremely dark background, slightly right-of-center composition leaving space for text on the left, photorealistic CGI render, cinematic, 8K, dramatic volumetric lighting, no text, no labels
```

**This scene is usually similar across professions** since it represents "thinking" universally. Vary the metaphor:
- Default: glowing brain / neural network
- Alternative: crystalline decision tree with branching paths
- Alternative: abstract crossroads of glowing pathways converging
- Alternative: translucent puzzle assembling itself in mid-air

**Overlay:** Near-opaque dark — maximum legibility for quiz text
```css
background: radial-gradient(ellipse 60% 60% at 50% 50%,
  rgba(0,20,40,0.5) 0%,
  rgba(4,6,16,0.88) 100%);
```
**Parallax:** 0.2x speed (subtle — quiz must focus on content)

---

### SCENE 05: OUTRO / WHAT'S NEXT

**Purpose:** Create a sense of infinite possibility, journey ahead, there's more to explore

**Prompt template:**
```
Wide cinematic landscape photograph of [INFINITE HORIZON METAPHOR: vast landscape, open road, data highway, expanding universe], a [PRIMARY_COLOR] [LIGHT SOURCE: beam, aurora, sunrise] at the vanishing point, [ATMOSPHERIC ELEMENTS: floating particles, luminous dust, glowing trails], the composition creates a powerful sense of journey and possibility, cinematic, epic scale, ultra wide angle, shot on IMAX camera, 8K, no people, no text, deep blacks, dreamlike and futuristic
```

**Example adaptations:**
- Data Analyst: "infinite data horizon with giant cyan light beam erupting from vanishing point, two streams of data flowing toward horizon"
- Creative Designer: "infinite gallery corridor with floating artworks dissolving into light at the vanishing point"
- Media Planner: "vast dark landscape with glowing channel pathways converging at a brilliant horizon point"
- HR: "infinite bridge of connected glowing profile nodes stretching to a warm horizon light"

**Overlay:** Bottom-up dark fade — text in lower half, sky open
```css
background: linear-gradient(to top,
  rgba(6,8,16,0.96) 0%,
  rgba(6,8,16,0.65) 50%,
  rgba(6,8,16,0.4) 100%);
```
**Parallax:** 0.25x speed

---

## Output Format

When generating prompts for a project, create a file `IMAGE_PROMPTS.md` with this structure:

```markdown
# [DEPARTMENT] — SCROLLYTELLING BACKGROUND IMAGES
## Text-to-Image Prompts · 5 Scenes
### Format: 1920 x 1080 px (16:9 HD) · Landscape

---

## GLOBAL STYLE DIRECTION
[Style description with palette hex codes]

---

## SCENE 01 · HERO
### Filename: `bg_01_hero.jpg` / `bg_01_hero.mp4`

**Full prompt:**
[Complete prompt text in code block]

**Overlay applied in code:** [Description + CSS]
**Parallax:** [Speed]

---
[Repeat for all 5 scenes]
---

## HOW TO USE
[Instructions for generating, naming, and placing files]
```

---

## Recommended AI Tools

- **Midjourney v6** — best for cinematic photorealism and lighting. Append `--ar 16:9`
- **Stable Diffusion XL + Cinematic LoRA** — best control over composition
- **Adobe Firefly** — safe for commercial use, good color grading
- **DALL-E 3** — good for abstract concepts
- **Sora / Runway Gen-3** — for converting to 8-second video loops

**Tip:** Run each prompt once, then use img2img / variations to get 3-4 options per scene. Pick the best-composed one for text legibility.

---

## Video Specifications

When converting images to video loops:
- **Duration:** Exactly 8 seconds
- **Resolution:** 1920x1080 minimum
- **Format:** MP4 (H.264)
- **Motion:** Subtle camera movement or environmental animation (particles, light pulses, flowing elements)
- **Loop point:** Motion must be seamless at the cut point — the crossfade engine handles a 0.5s blend but the less visible the cut, the better
- **Audio:** Videos are muted by default. If ambient sound is added later, keep it atmospheric and non-distracting
