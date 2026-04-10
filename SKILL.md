---
name: scimotion-animator
description: |
  Build HTML5 animations for science explainer videos using GSAP + inline SVG.
  Creates 1920×1080 horizontal animated pages with draw-on sketch-style SVG illustrations,
  synchronized subtitles, and scene transitions — all driven by a TTS timing manifest.
  
  Use when: (1) creating GSAP animation from a video script, (2) building SVG draw-on animations,
  (3) making an animated HTML page synced to narration audio, (4) designing scene visuals for explainer videos.
  
  Triggers: "build animation", "做动画", "GSAP animation", "SVG animation", "draw-on",
  "HTML animation", "animate the scenes", "scene animation".
---

# SciMotion Animator

Build HTML5/GSAP/SVG animations for science explainer videos.

## Input

- **Scene script**: narration text + visual descriptions per scene
- **manifest.json**: per-scene audio durations (from scimotion-tts)
- **Audio files**: `audio/scene01.mp3 ... sceneNN.mp3`

## Output

Single `animation.html` file with:
- All scenes as `<div class="scene">` containers
- Inline SVG illustrations (sketch style)
- GSAP master timeline synced to manifest durations
- Subtitle bar synced to narration
- Space/click to play + `?render` mode for Puppeteer

## Start from Template

Copy `assets/animation-template.html` and fill in scenes. The template includes all boilerplate: styles, subtitle system, progress bar, play trigger, render mode.

## Timeline Construction

Read `manifest.json`, calculate scene start times:

```javascript
const GAP = 0.8;
const scenes = Object.entries(manifest).sort(([a],[b]) => a.localeCompare(b));
let t = 0;
const schedule = scenes.map(([id, s]) => {
  const start = t;
  t += s.duration + GAP;
  return { id, start, duration: s.duration };
});
const TOTAL = t - GAP;
```

For each scene at its `start` time:
1. Fade out previous scene (0.5s)
2. Fade in current scene (0.5s)
3. Play scene audio via `setTimeout`
4. Animate SVG elements (draw-on, fade, bounce)
5. Show subtitles synced to narration phrases

## The 2-Second Rule

**No static frame may last longer than 2 seconds.** Fill every moment with motion:

| Technique | When to use |
|-----------|-------------|
| Draw-on (`strokeDashoffset → 0`) | SVG elements appearing |
| Fade in (opacity 0→1, 0.3–0.5s) | Text, labels, UI elements |
| Bounce in (`scale:0→1, back.out(1.7)`) | Emphasis, key numbers |
| Breathing (`scale: 0.98↔1.02, sine.inOut`) | Idle elements staying on screen |
| Float / drift (subtle y oscillation) | Background elements |
| Typewriter (per-character reveal) | Long text blocks |
| Counter animation (number roll) | Data / statistics |

## SVG Style Guide

```svg
<svg viewBox="0 0 100 100" fill="none" stroke="currentColor"
     stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
```

- Pure stroke, no fills (sketch feel)
- `stroke-width: 2–2.5`
- `currentColor` → control color via CSS `color` property
- Simple hand-drawn lines, not precise geometry
- For draw-on: add class `draw` to parent, CSS sets `stroke-dasharray/dashoffset: 2000`

## Color Palette

| Use | Hex |
|-----|-----|
| Accent / title | `#e53e3e` |
| Positive / correct | `#22c55e` |
| Negative / wrong | `#ef4444` |
| Neutral / muted | `#4a5568` |
| Info / data | `#3b82f6` |
| Gold / money | `#eab308` |
| Dark background | `#0a0a1a` |
| Paper background | `#f5f0e8` gradient |

Alternate dark and paper backgrounds between scenes for visual variety.

## Subtitle System

```javascript
function showSub(tl, text, timePos) {
  tl.to(subEl, {opacity:0, duration:0.15}, timePos);
  tl.call(() => { subEl.textContent = text; }, null, timePos + 0.15);
  tl.to(subEl, {opacity:1, duration:0.2}, timePos + 0.15);
}
```

Break narration into subtitle chunks of 10–20 characters. Time each to the approximate spoken position within the scene.

## Layout

- Canvas: 1920×1080, `overflow: hidden`
- Subtitle bar: bottom center, 60px from bottom, `z-index: 200`
- Scenes: absolute positioned, full viewport
- Font: `"PingFang SC", "Noto Sans SC", system-ui, sans-serif`

## Required HTML Attributes

```html
<html lang="zh-CN" translate="no">
<meta name="google" content="notranslate">
<meta name="viewport" content="width=1920">
```

## Render Mode (`?render`)

When URL has `?render` parameter:
- Hide play hint overlay
- Auto-start playback
- Expose `window.totalDuration` and `window.seekTo(t)` for Puppeteer

## Reference

See [references/video-standard.md](references/video-standard.md) for full production standard including known pitfalls and rendering specs.
