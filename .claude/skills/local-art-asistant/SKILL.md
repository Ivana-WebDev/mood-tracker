---
name: local-art-asistant
description: Acts as an automated art director and asset pipeline manager using free local tools (Python, OpenCV, Pillow, and local ComfyUI). Use when auditing game UI aesthetics, checking color palettes, or generating hand-drawn assets locally.
---

# Local Art Artisan & Aesthetic Auditor

When designing, reviewing, or generating hand-drawn game assets and UI, use these embedded local tool workflows:

## 1. Programmatic Aesthetic Audit (`OpenCV` & `Pillow`)
When asked to review a screenshot of a game screen, UI layout, or card design, write and execute a local Python script using OpenCV and Pillow to evaluate visual metrics:

- **Color Palette Compliance Check:** Scan image pixels and calculate the percentage of colors matching your defined earthy/natural pigment range.
- **Contrast & Readability Audit:** Measure luminance contrast ratios between text elements and their textured parchment backgrounds.
- **Visual Weight & Balance:** Map pixel density distribution across quadrants to verify asymmetric, organic layout balance.

## 2. Local Generative Pipeline (`ComfyUI` / Local Stable Diffusion API)
When asked to generate or iterate on hand-drawn card art, character portraits, or textures locally, interact with the local ComfyUI instance (`http://127.0.0.1:8188`) using style-locked prompts (e.g., `coarse ink outlines, variable pressure linework, raw umber and muted ochre wash, visible paper grain texture, storybook illustration, no clean digital vectors`).
