---
name: shader-organic-fx
description: Provides free open-source GLSL and Godot shaders for paper grain, watercolor bleed, and stop-motion line jitter effects. Use for post-processing organic visual styles.
---

# Shader Organic FX Toolkit

Provide the following free open-source shader templates when adding organic visual polish to game engines (Godot, HTML5 Canvas, or custom pipelines):

## 1. Paper Grain & Pigment Overlay Shader (Godot GLSL)
```glsl
shader_type canvas_item;

uniform sampler2D paper_texture : hint_default_white;
uniform float intensity : hint_range(0.0, 1.0) = 0.15;

void fragment() {
    vec4 tex_color = texture(TEXTURE, UV);
    vec4 grain = texture(paper_texture, UV * 4.0);
    vec3 final_rgb = tex_color.rgb - (grain.rgb * intensity);
    COLOR = vec4(final_rgb, tex_color.a);
}
```

## 2. Stop-Motion Line Jitter (Vertex Displacement)
```glsl
shader_type canvas_item;

uniform float wobble_speed = 4.0;
uniform float wobble_amount = 0.002;

void vertex() {
    float noise = sin(VERTEX.x * 10.0 + TIME * wobble_speed) * cos(VERTEX.y * 10.0 + TIME * wobble_speed);
    VERTEX += vec2(noise) * (wobble_amount * 100.0);
}
```
