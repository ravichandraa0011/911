# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.0.0] - 2026-12-31

### Added
- **Sobel-Lite Optical Rim Sharpening (`bakeFrame`):** Real-time edge-gradient boost carves sharper Porsche fender creases, roof flylines, louvers, mirrors, hood ducts, and diffuser fins across all `360 × 120` micro-ASCII angles.
- **Caliper Shutter & Spiral Vortex Ignition (Act 1):** Pure-symbol `[` `]` caliper shutter opens into a swirling Z-depth `911` vortex assembling into the front GT3 RS.
- **Breathing Monochrome Optics & Needle Glints (Act 2):** Subtle breathing zoom plus pure-white vertical optical needle glints pulsing in sync with the HD Matrix LED double-blink (zero red/blue tint on front headlights).
- **Double Counter-Rotating Showroom Turntable (Act 3):** Added an inner counter-rotating degree ring, black-glass base floor reflection, and overhead Stuttgart softbox light sweep.
- **Forward Headlight Cone & PDK Upshift Punch (Act 4A/4B):** Added wet-asphalt forward headlight cone rays ahead of the bumper and an ultra-brief optical shutter flash at peak PDK upshifts (`p = 0.51, 0.58, 0.65`).
- **Wet-Asphalt Lightbar Mirror & Asymmetric Flat-6 Exhaust Plumes (Act 4C):** Rippling crimson LED lightbar reflection smeared onto the wet highway beneath the widebody tires, paired with asymmetric left/right fiery spark-colored (`white -> gold-amber -> orange-red`) exhaust overrun plumes.
- **Brushed-Platinum Title Sweep & Expanding Framing Bars (Act 5):** Diagonal white specular sweep gliding across `RAVICHANDRAA` with expanding monochrome/crimson editorial framing bars cleanly beneath `911`.

## [4.1.1] - 2026-12-31

### Changed
- **Spark-Colored Exhaust Special Characters & Red-Hot Brake Rotors:** Kept the entire Leica Monochrom Noir canvas (bodywork, headlights, sky speed blades, tunnel strobes, bokeh, rain) strictly obsidian black + pure silver/white special characters & `911`, with Porsche red strictly where required (rear `r=54` LED lightbar, taillight trail, peak redline ticks, road cat's-eyes, glowing ceramic brake rotors, and `911` badge) and fiery **white-hot → gold-amber → orange-red** spark-colored characters (`*`, `!`, `9`, `1`, `^`) exclusively for exhaust flames and overrun sparks in Acts 4A/4B and 4C.

## [4.1.0] - 2026-12-31

### Changed
- **Pure Leica Monochrom Noir Palette (Zero Extra Colors):** Stripped all blue, cyan, orange, amber, and yellow tints across the body shading, `---911>` speed blades, overhead tunnel light strobes, tunnel bokeh, exhaust overrun jets, exhaust sparks, shift lights, and wheel cores — leaving strictly obsidian black + pure silver/white special characters & `911`, with **one single surgical Porsche red accent** (`#ff1128`) reserved for the rear `r=54` LED lightbar, peak redline tick, road `911` dash accent, and the `911` finale badge.

## [4.0.1] - 2026-12-31

### Changed
- **Pure Monochrome White/Silver Front Headlights:** Stripped all color tint from front headlights, nose headlight beams, eyelid blink line, opening slit, and finale glint (`#ffffff` core + `#d8dce2` silver halo) — keeping zero red or blue on front optics.

## [4.0.0] - 2026-12-31

### Changed
- **Authentic Ice-White / Sapphire-Blue 4-Point HD Matrix LED Headlights:** Replaced the cartoon red front headlights with real Porsche 992 GT3 RS xenon optics (`#ffffff` blinding core, `#8cd0ff` / `96,194,255` sapphire-ice halo and wide anamorphic flares) plus cool GT-Silver metallic shading (`pow(lum, 0.91)`). Crimson red is now reserved authentically for the rear full-width `r=54` LED lightbar, glowing ceramic brake rotors, peak redline shift lights, and the `911` badge.
- **Titanium-Blue / Amber / White Exhaust Overrun Flames (`drawTitaniumFlame`):** Replaced flat red exhaust flares with real titanium Akrapovič-style overrun flames (`68,168,255` titanium-blue outer → `255,164,28` amber mid → `255,253,240` white core) and matching blue/amber spark trails in Acts 4A/4B and 4C.
- **Removed Horror Effects in Favor of Viral Night-Tunnel Cinematography:** Removed jagged lightning bolts, hellfire ash, and red chromatic splits; replaced with clean high-velocity tunnel bokeh (`drawTunnelBokeh`), subtle silver-blue ignition echoes, and editorial sapphire/white glints cleanly positioned beneath `911` on the end-card.

### Added
- **GT3 RS Sport Plus Shift-Light Bar (`drawShiftLights`):** Pure-symbol top-center cluster shift lights (`| | |`) transitioning ice-blue → amber → flashing redline across Acts 4A/4B and 4C, rendered cleanly above the sky speed blades.
- **Overhead Night-Tunnel Light Strobes (`drawOverheadTunnelLights`) & Multi-Color `---911>` Speed Blades:** Cool-white, xenon ice-blue, sodium amber, and carmine speed streaks whipping past the roofline alongside receding `1/z` tunnel ceiling ribs and brighter crimson `*` road-edge cat's-eyes in Act 4C.
- **Dual-Voice Flat-6 `9,000 RPM` WebAudio Synth:** Added high-rev harmonic scream oscillator (`howlOsc` / `howlGain`) layered over the boxer-6 rumble for authentic Sport Plus tone (remains silent until user click/keypress).

## [3.0.0] - 2026-12-31

### Changed
- **Blood-Red Demon PDLS Eyes (`#ff001e` outer, `#fff5f7` hot core):** Transformed front (`EYE_L`/`EYE_R`) and side-profile nose headlights into blazing crimson demon optics with piercing horizontal flares and gunmetal/blood-tinted silver body shading (`pow(lum, 0.90)`).
- **Heavy `911` Saturation (`lum >= 0.30`):** Lowered `SEQ_911` luminance threshold across bodywork panels, creases, diffusers, and wheels while tightening `STORM_CHARS` to `"911911911911!>=<*#"`.

### Added
- **Pure-Glyph Crimson Lightning & Hellfire Ember Ash:** Added jagged pure-character lightning bolts (`drawLightningBolt`) across Acts 2, 4A/4B, 4C, and 5 plus `64` rising ember ash particles (`drawHellfireEmbers`).
- **Chromatic Shockwave Splits:** Added offset split-channel glyph echoes on Act 2 eye snaps and Act 4A/4B overdrive/backfire pops.
- **Twin 3-Layer Rear Afterburner Plumes & Overdrive Surge:** Added triple-layer flame jets (`#ff3c0c`, `#ff9b18`, `#fffad2`) blasting from both oval exhausts in Act 4C alongside a `210`-col electric-crimson `r=54` LED lightbar flare, `108` speed blades (`64` top / `44` bottom), `84` rain slashes, and `96` spark particles.
- **Gesture-Unlocked Flat-6 `RAPPAPAPA` WebAudio Synth:** Optional synthesized boxer-6 rumble and backfire bangs (`unlockAudio`, `triggerBackfireBang`) that remain silent until the user clicks or presses a key (no autoplay).

## [2.2.0] - 2026-12-31

### Added
- **RAPPAPAPA Anti-Lag Exhaust Pop-and-Bang Engine (`rapBeat` / `rapPop`):** Rhythmic rapid-fire detonation jets erupting in hot white → amber → electric crimson `#ff0a24` directly from the side exhaust and both oval rear tailpipes, synced with chassis recoil shake and `68` `9`/`1`/`*`/`!` spark bursts.
- **MAX `911` Body Saturation (`lum >= 0.36`):** Every sculpted panel, crease, louver, diffuser, mirror, and wheel spoke now weaves repeating `911` while keeping HD `360 × 120` Leica sharpness.
- **Triple Velocity Echo Afterimages & Red-Hot Brake Rotors:** Three offset echo silhouettes trail behind the speeding 911 on overdrive/upshifts/pops, with glowing red-hot carbon-ceramic brake discs spinning inside both wheels.
- **Overdrive Visual Surge:** `82` white & blood-red `---911>` speed blades, `72` diagonal `/` rain slashes, `2.55×` opening Z-depth `911` storm slam (`"911911911911!>=<*"`), and `168`-col electric-crimson `r=54` LED lightbar flare.

## [2.1.0] - 2026-12-31

### Added
- **Heavy `911` DNA Throughout Bodywork & Effects:** Literally wove repeating `911` (`SEQ_911`) straight across all bright metallic highlights (`lum >= 0.52`), the `RAVICHANDRAA 911` finale strokes, showroom turntable ring ticks, horizontal flares, speed blades (`---911>`), road markings (`==911==`), and exhaust bursts (`9`, `1`, `*`) — keeping 100% HD `360 × 120` photorealism.
- **Aggressive GT3 RS Contrast & Dynamics:** Sharper Leica tonal curve (`pow(lum, 0.96)`), deeper laser crimson `#ff182c`, denser `911`-heavy storm (`"911911911/-=*<>#"`), harder upshift kicks (`shiftKick * 12`), double velocity echo afterimages, hotter amber-to-crimson exhaust backfire flames (`42` particles), and stronger `rear180` LED lightbar scan pulse.

## [2.0.0] - 2026-12-31

### Changed
- **HD `360 × 120` Micro-ASCII Engine (`43,200` cells — `2.25×` higher resolution):** Upgraded from chunky `240 × 80` to razor-fine `360 × 120` native-DPI cells so mirrors, quad-LED PDLS domes, hood NACA ducts, oval exhaust rims, rear decklid louvers, and round wheels render with photographic clarity.
- **Zero-Banding `4×4` Bayer Ordered Dither + 23-Step Optical Ramp:** Replaced banded 12-step ramp with smooth `" .',:;-~=+<>!?/()[]19#%@"` ramp (strictly special characters + `9`/`1`, zero letters) and true Leica black-point contrast curve (`lerp(24, 255, pow(lum, 1.04))`).
- **Exact Pixel-Verified `rear180` LED Lightbar:** Moved crimson/hot-white Porsche 992 full-width LED lightbar to its true measured row `r = 54` (`c = 78..281`) instead of hitting the rear window/fenders.
- **Luxury Minimalist Composition:** Removed clutter overlapping the car body (boxy gantry beams, text across bumper, stray sky triangles) and replaced with clean restrained wet-asphalt reflection, subtle road edges strictly outside widebody tires, and embers aligned to the actual oval dual tailpipes.

## [1.1.0] - 2026-12-31

### Added
- **GT-Silver Metallic 3D Shading:** Cool slate shadows (`#384457` range) → brushed steel midtones → crisp titanium-white specular highlights across every Porsche 911 frame (100% pure colored glyphs, zero gradients).
- **3-Layer Porsche LED Lightbar & Ice-Blue Xenon PDLS Tint:** Hot-white filament core (`#fff0f2`) + laser crimson blades (`#ff2638`) on rear views and ice-blue `#d8eeff` Xenon headlights on front/side views.
- **3D Warp-Tunnel Storm Assembly:** Particles project out of `zScale` depth (`1.85 → 1.0`) directly onto the GT-Silver front GT3.
- **3D Rotating Showroom Turntable (`Act 3`):** Double-ring perspective ellipse platform (`+`, `9`, `1`, `=`, `-`) rotating cleanly around the 8-angle orbit with front-arc occlusion wrapping the widebody flanks.
- **True `1/z` 3D Perspective Rear-Chase Highway (`Act 4C`):** Extruded concrete shoulder barriers, dense wet-asphalt grain, crimson cat's-eye studs, receding overhead steel gantry arches with LED lamps, and shimmering upside-down wet-asphalt mirror reflection of the `180°` widebody 911 & LED lightbar.

### Fixed
- **Surgical Side-Wing Crop (`wingRow: 55, colMin: 50, colMax: 189`):** Removed horizontal studio-floor haze wings extending beyond the `180°` rear widebody tires.
- **Clean Top Slow-Mo Marker Positioning:** Nudged symmetrical red ticks clear of the front GT3 roofline.

## [1.0.0] - 2026-12-30

### Added
- Zero-dependency, single-file `index.html` rendering a Porsche 911 on a `240 × 80` native-DPI HTML5 `<canvas>` strictly with special characters and digits `9`/`1`.
- Opening crimson glyph slit-cut (`---===19*91===---`) and staggered `easeOutCubic` snowstorm assembly into the front 911 GT3.
- Extreme close-up pull-back (`1.58× → 1.02×`) on blinking PDLS headlight eyes with pure-glyph horizontal flares.
- Complete 8-angle `360°` studio turntable orbit (`0° → 45° → 90° → 135° → 180° → 225° → 270° → 315° → 360°`) with dolly-breath zoom.
- Extended night highway run (`44% → 72%`) with distant suspension bridge, parallax city skyline, `9=1` tunnel ribs, diagonal `/` rain, wet-asphalt reflection, motion-echo afterimages, tire water-spray rooster-tails, and upshift kicks.
- Clean `180°` dead-rear widebody chase (`72% → 86%`) on a 3-lane perspective highway (`=911=` → `==911==` → `===911===`) with receding light poles, twin diffuser exhaust sparks, `~` heat shimmer, and sweeping lightbar scan pulse.
- Three time-dilated bullet-time slow-motion beats (`timeScale` down to `0.16×`) across eye awakening, highway overdrive, and rear-chase glide.
- Pure-character ARRI-style corner viewfinder brackets, slow-motion marker ticks, and live bottom-right `911` RPM bar.
- `RAVICHANDRAA 911` grand end-card with ambient drifting dust motes and expanding crimson framing lines.
- Controls: Scroll scrubbing, `8.5s` `ArrowDown` hold (`ArrowUp` rewinds), click-to-blink, and a subtle `3px` bottom-right trigger for an `18s` autonomous commercial run.
- Professional GitHub scaffolding: MIT `LICENSE`, automated CI purity & syntax check workflow, issue/PR templates, showcase screenshots in `assets/`, and GitHub Pages configuration.
