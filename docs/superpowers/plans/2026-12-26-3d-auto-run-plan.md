# RAVICHANDRAA 911 — True 3D Depth & Stealth 14s Auto-Run Plan

## Goal
Transform the pure special-character + `9`/`1` photorealistic Porsche 911 ASCII experience (`index.html`) into a **genuine 3D volumetric holographic sculpture** with a **secret, unrecognizable trigger dot** that plays a full **14-second autonomous cinematic run** (exceeding the 10-second minimum).

## Architecture
1. **Per-Pixel 3D Depth Extrusion (Zero External Assets)**
   - In `build_index.py`, compute a smooth normalized **Z-depth elevation map** for each encoded frame (`front`, `side`, `rear`) combining luminance relief + curved automotive dome profile (closer along front nose/headlights/fenders/haunches/roof crest, deeper into shadows/floor).
   - Project every character particle through a **real 3D perspective camera transform** (`fov`, `rotX`, `rotY`, `camZ`) using continuous pointer tilt + cinematic orbital camera motion across every act.
   - Add a subtle offset **3D depth backplate / chromatic parallax edge** during fast camera swings and Act 4 turbo launch for unmistakable physical thickness.

2. **Multi-Layer 3D Scene Depth**
   - **Deep Background (Z < 0):** Drifting receding 3D starfield/garage dust of tiny `.` `:` `'` glyphs.
   - **3D Perspective Road Grid:** Converging vanishing-point highway lines and rushing `9`/`1` center dashes beneath the car during side/run/rear acts.
   - **3D Hero Car Point-Cloud:** ~14,960 pure special-character + `9`/`1` particles flying forward/backward along the Z-axis during morph transitions (`storm` → `front eyes` → `side profile` → `hyper-speed run` → `rear 3/4 lightbar` → `RAVICHANDRAA 911`).
   - **3D Volumetric Headlight Bloom & Exhaust Sparks:** Soft radial xenon glare on the blinking front eyes + glowing exhaust ember pops + 260 multi-depth parallax wind streaks during the turbo run.
   - **3D Extruded Finale:** `RAVICHANDRAA` + crimson `911` with an offset deep-shadow backplate floating in 3D parallax over the softly blinking front 911 GT3 eyes.

3. **Stealth Unrecognizable Trigger (Only User Knows)**
   - Single `10px × 10px` hit area showing only a subtle `3px` dim dot (`opacity: 0.14`, no label, no border, no tooltip, `cursor: default`) in the **bottom-right corner** (`right: 14px; bottom: 14px`).
   - Clicking starts/replays a **14.0-second** autonomous timeline (`DURATION_MS = 14000`) with custom cinematic pacing across all 7 acts:
     - `0.0–1.0s`: Dark void + receding 3D dust + sleeping slits
     - `1.0–2.6s`: Z-axis 3D ASCII storm explosion
     - `2.6–5.4s`: Staggered flight into 3D front 911 GT3 eyes + living double-blink & camera push-in
     - `5.4–7.2s`: 3D spiral vortex morph into side profile
     - `7.2–9.8s`: Hyper-speed 3D turbo run (parallax streaks, blurred wheels, crimson trail, chromatic split)
     - `9.8–11.8s`: 3D shockwave morph into rear 3/4 + blazing `#ff2638` lightbar camera sweep
     - `11.8–14.0s`: 3D extruded `RAVICHANDRAA 911` finale + winking background eyes
   - Any manual scroll immediately yields control back cleanly; clicking the dot again pauses/restarts.

## Verification
- Run `build_index.py` → regenerate self-contained `index.html`.
- Run purity audit (`FORBIDDEN A-Z/a-z: NONE (100% PURE!)`) + test the 14s auto-run timing function.
- Capture fresh uncached `1440×900` headless Edge screenshots at 3D front tilt, 3D vortex morph, hyper-speed 3D run, 3D rear lightbar, and 3D extruded `RAVICHANDRAA 911` finale, and inspect each with `read_file`.
