# RAVICHANDRA 911 — Design Spec

## Intent
Create a dramatic, scroll-driven, 3D-feeling ASCII/kaomoji Porsche 911 experience built strictly from **special characters and the digits `9` and `1`**, culminating in a high-speed run and a sculpted **`RAVICHANDRA 911`** character reveal. Alongside the runnable project, deliver a complete reusable one-shot master prompt (`PROMPT.md`).

## Goals
- Authentic Porsche 911 (992/991 Carrera) silhouette rendered in real time from a true 3D parametric mesh onto a high-DPI monospace canvas using only special characters (`!@#$%^&*()_+-=[]{}|;:'",.<>?/\~\``) and digits `9` and `1`.
- Iconic twin frog-eye headlights that wake up and **blink like two expressive ASCII/kaomoji eyes** before projecting volumetric beams across the dark.
- Seamless scroll-driven choreography from pitch-dark chaotic static → blinking headlight eyes → `911` genesis → full 3D orbit reveal → high-speed turbo run → **`RAVICHANDRA 911`** finale.
- Smooth 60fps rendering, inertia-damped scrolling, hands-free Auto-Drive toggle, Replay, click-to-blink high beams, subtle pointer parallax, and opt-in synthesized flat-six audio.
- Zero build step / zero external runtime dependencies so `index.html` runs instantly by double-click or any static server.

## Non-Goals / Anti-Goals
- No external images, 3D GLB files, SVG car illustrations, or generic CSS-scaled flat ASCII blocks.
- No cluttered UI cards, gradients, marketing copy, or bright neon themes.
- No alpha letters (`A-Z`, `a-z`) in the rendered canvas scene except the sculpted block-letter shapes of **`RAVICHANDRA 911`** (whose strokes are themselves made solely of special characters and `9`/`1`).

## Palette & Visual Tokens
- `--void`: `#030305` (pitch-dark garage void)
- `--chaos-ink`: `#2d3140` (ambient drifting special characters)
- `--steel-911`: `#cdd6e4` (metallic GT-Silver body shading)
- `--xenon-beam`: `#f5f9ff` (4-point PDLS LED headlight eyes & beams)
- `--taillight-red`: `#ff2638` (full-width rear LED lightbar & speed trails)
- `--signal-amber`: `#ffad33` (launch sparks & peak RPM accents)

## Architecture Approaches Considered
1. **Real-Time 3D Parametric Mesh + Z-Buffer Edge-Aware ASCII Engine (Selected):** Fast (<2 ms/frame on canvas at ~160×58–220×72 cells), millimeter-accurate Porsche 911 flyline/frog-eye fenders/rear haunches, true 3D camera orbit, orientation-matched contour glyphs (`/`, `\`, `|`, `_`, `-`), reflections, spinning 3D wheels, and zero dependencies.
2. **Layered Hand-Crafted ASCII Frames + CSS 3D:** Lighter code but cannot smoothly orbit in true 3D perspective.
3. **Full Three.js WebGL Post-Process Shader:** Heavy CDN dependency and breaks offline `file://` execution; unnecessary for a ~12,000-cell ASCII matrix where a custom software rasterizer gives tighter glyph/edge control.

## Scroll Choreography (0% → 100%)
1. **0–10% Void Chaos:** Pitch darkness filled with tilted drifting special characters and sleeping eye slits.
2. **10–24% Awakening Eyes:** Twin round 911 headlights wake up, perform an expressive double-blink like kaomoji eyes, ignite 4-point PDLS LED cores, and throw volumetric beams forward.
3. **24–38% `911` Genesis:** Light beams carve a pulsing 3D `911` emblem while drifting characters magnetize onto the emerging 911 nose and fenders.
4. **38–62% 3D Orbit Reveal:** Smooth camera orbit from dead-front → front 3/4 → iconic side profile → rear 3/4 showcasing the full-width red lightbar, wide hips, ducktail, spinning wheels, and wet-asphalt reflection.
5. **62–82% High-Speed Run:** Car locks into a dynamic chase/profile stance, chassis squats, wheels blur, speed streaks/road dashes accelerate, exhaust spits sparks, and red light trails stretch across the screen.
6. **82–100% `RAVICHANDRA 911` Finale:** Massive sculpted block banner **`RAVICHANDRA 911`** built strictly out of special characters & `9`/`1` locks into center above the idling 911, which delivers a confident final wink/blink.
