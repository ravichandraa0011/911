# One-Shot Master Prompt — RAVICHANDRA 911 (3D ASCII / Kaomoji Porsche 911)

Copy and paste everything inside the code block below into Antigravity (or any coding AI) whenever you want to recreate or evolve this project in a single shot.

```text
Act as a world-class creative technologist, graphics programmer, and automotive visualization engineer.

Build a complete, zero-dependency, single-file `index.html` interactive web experience called **RAVICHANDRA 911** — a cinematic, scroll-driven, real-time **3D Porsche 911 (992 Carrera)** rendered STRICTLY using **ASCII special characters, kaomoji/emoticons, and the digits `9` and `1`**.

### STRICT CREATIVE & CHARACTER RULES
1. NO images, NO SVGs, NO external 3D `.glb` models, NO Three.js CDN dependencies, NO generic CSS-scaled flat ASCII doodles.
2. Every pixel of the scene (dark chaos void, blinking headlight eyes, volumetric light beams, 3D Porsche 911 body, glass, wheels, road, speed lines, exhaust flames, wet-asphalt reflection, and finale banner) must be drawn onto a high-DPI monospace `<canvas>` using ONLY special characters (`!@#$%^&*()_+-=[]{}|;:'",.<>?/\~\``) and the digits `9` and `1`.
3. Do NOT place regular `A-Z` or `a-z` letters inside the rendered ASCII canvas (except the big sculpted pixel-block shapes of `RAVICHANDRA 911` in the finale, whose strokes themselves are strictly composed of special characters and `9`/`1`).
4. Visual palette:
   - True pitch-dark obsidian void `#030305` (no washed-out gray, no neon purple/pink templates, no SaaS card chrome)
   - Dim chaos characters `#2d3140`
   - Cool GT-Silver metallic bodywork `#cdd6e4`
   - Blinding xenon PDLS headlights `#f5f9ff`
   - Iconic full-width Porsche rear LED lightbar `#ff2638`
   - Subtle amber launch/exhaust sparks `#ffad33`

### TRUE 3D ARCHITECTURE (NOT FLAT CSS!)
Write a real-time **parametric 3D mesh + Z-buffer edge-aware ASCII software rasterizer** in vanilla JavaScript:
- Target 60fps at `~140x52` to `220x80` monospace cells scaled cleanly to DPR and viewport width (including mobile).
- Match cell aspect ratio (`cellW ≈ fontSize * 0.605`, `cellH ≈ fontSize * 1.12`) so circular headlights and wheels stay truly round!
- Model the authentic **Porsche 911 (992 Carrera)** proportions (+Z front, +Y up, +X right):
  - Length ~4.52m (`z ∈ [-2.26, +2.26]`)
  - Low diving front frunk hood flanked by **dramatically raised frog-eye fender headlight pods** (key 911 signature!)
  - Steeply raked windshield flowing into the **unbroken curved 911 fastback flyline** down to the rear decklid
  - Tucked door waist flaring aggressively into **wide rear haunches (`±0.985m`)**
  - Deep wheel arches housing 4 **rotating 3D twin-5-spoke RS/Fuchs wheels** with wider rear rubber and red brake calipers
  - Full-width recessed **red LED rear lightbar (`#ff2638`)**, subtle GT rear wing + twin pylons, side mirrors, front splitter lip, and dual center exhaust tips
  - **2 tilted circular headlight assemblies** with outer chrome rings and 4-point PDLS LED matrix dots
- Enforce outward normals so zero faces disappear from any 360° angle.
- Run a **Z-buffer silhouette & crease edge detector** after rasterization to replace boundary pixels with direction-aligned ASCII edge glyphs (`|`, `_`, `-`, `/`, `\`) so the 3D volume looks razor-sharp.
- Add a mirrored, rippled **wet-asphalt reflection** directly beneath the tires.

### SCROLL CHOREOGRAPHY (0% → 100%, smooth inertia damping across a ~760vh scroll track)
1. **0–10% — Pitch-Dark Chaos:** Deep obsidian darkness with 340+ drifting angled special characters and `9`/`1` digits, plus two faint sleeping slits `=---=   =---=`.
2. **10–24% — Blinking Headlight Eyes:** As scrolling begins, the twin circular Porsche 911 headlights wake up and perform an **expressive organic double-blink like two living kaomoji eyes** (`(===)` → `(~@~)` → `(*9*)` / `(*1*)` with blazing 4-point PDLS LED matrix dots), firing flickering **volumetric headlight cones** made of special characters and `9`/`1` forward into the dark.
3. **24–38% — `911` Genesis:** Light beams carve a huge glowing **`911`** emblem sculpted from `9`, `1`, `#`, `@` with a sweeping highlight and red 3D shadow. Chaos particles magnetically swarm onto the 3D Porsche 911 front end.
4. **38–62% — Full 3D Orbit Reveal:** Smooth camera orbit from dead-front → dramatic front 3/4 → iconic pure side flyline profile → aggressive rear 3/4 showing wide haunches, spinning 3D wheels, GT wing, and glowing `#ff2638` full-width rear lightbar.
5. **62–82% — High-Speed Turbo Run:** Car locks into a low dynamic profile/chase view and accelerates hard — chassis squats & bounces, wheel spokes blur into `@`/`9`/`~` motion rings, horizontal speed lines & `911` perspective road dashes race past, exhaust tips spit glowing amber/red sparks (`*`, `9`, `~`), and red taillight ribbons streak across the screen.
6. **82–100% — `RAVICHANDRA 911` Finale:** Massive bold sculpted ASCII banner **`RAVICHANDRA`** + glowing red **`911`** (built strictly from special characters and `9`/`1` digits with 3D red drop extrusion and sweeping light sheen) locks into frame above the idling hero 911, whose twin headlight eyes deliver periodic expressive winks/blinks.

### INTERACTION & POLISH
- Ultra-minimal symbol-only HUD: `[ 911 ]`, act counter (`0/5`–`5/5`), live pure-symbol kaomoji mood (`( - _ - )` → `( @ _ @ )` → `( * _ * )` → `( 9 _ 1 )` → `( > _ < )` → `( @ _ - )`), RPM climbing `000` → `911`, horizontal ASCII tach bar, and vertical right-edge tick rail.
- Controls: `[ ▶ ]` hands-free Auto-Drive cinematic cruise, `[ ♪ ]` opt-in Web Audio Porsche flat-six boxer synth (muted by default, rises with RPM & scroll speed), `[ ↻ ]` smooth replay.
- Subtle pointer/mouse 3D parallax tilt.
- Click anywhere on canvas to trigger a crisp high-beam headlight double-blink!
- Respect `prefers-reduced-motion` and ensure crisp responsiveness down to mobile viewports.

### QUALITY CHECK
After creating `index.html`, run it in a real browser, inspect screenshots at scroll progress `0.00`, `0.15`, `0.28`, `0.48`, `0.62`, `0.74`, and `0.95`, verify zero console errors, verify the car is unmistakably recognizable as a Porsche 911 (raised frog-eye headlights, sloped fastback flyline, wide rear hips, full-width red rear lightbar), and refine lighting, framing, or glyph contrast until every act looks like an award-winning creative-coding showcase.
```
