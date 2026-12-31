<div align="center">

# RAVICHANDRAA 911

**A cinematic Porsche 911 experience rendered strictly with special characters and `9` / `1` digits on a high-DPI HTML5 Canvas.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-ff2638?style=for-the-badge)](https://ravichandraa0011.github.io/911/)
[![CI](https://github.com/ravichandraa0011/911/actions/workflows/ci.yml/badge.svg?style=for-the-badge)](https://github.com/ravichandraa0011/911/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-white?style=for-the-badge)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-black?style=for-the-badge)](#-technical-highlights)

<br />

<img src="assets/hero-front.png" alt="RAVICHANDRAA 911 — Front GT3 in Pure Special Characters and 9/1" width="100%" />

</div>

---

## Showcase

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/turntable-3d.png" alt="3D showroom turntable platform orbit" />
      <br /><sub><b>3D Showroom Turntable (<code>?p=0.33</code>)</b> — Double counter-rotating ellipse platform, studio floor reflection, softbox sweep &amp; <code>r=54</code> LED lightbar</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/highway-bullettime.png" alt="Highway bullet-time slow motion run" />
      <br /><sub><b>Highway Bullet-Time (<code>?p=0.618</code>)</b> — <code>0.16×</code> slow-mo, white headlight cone, red brake rotors, shift-light bar &amp; fiery exhaust sparks</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/rear-chase.png" alt="180° dead-rear widebody chase on 3D 1/z highway" />
      <br /><sub><b>3D 180° Rear-Chase Glide (<code>?p=0.79</code>)</b> — Wet-asphalt lightbar reflection, receding tunnel ribs &amp; twin fiery exhaust spark plumes</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/finale-endcard.png" alt="RAVICHANDRAA 911 end-card finale" />
      <br /><sub><b>Grand End-Card (<code>?p=0.96</code>)</b> — <code>RAVICHANDRAA 911</code> with brushed-platinum sweep &amp; winking monochrome GT3 eyes</sub>
    </td>
  </tr>
</table>

---

## Scene Timeline

| Progress | Act | Highlights |
| :---: | --- | --- |
| `0% → 14%` | **Caliper Shutter & Vortex** | Pure-symbol `[` `]` caliper shutter snaps open into a swirling `911` Z-depth vortex that locks into the front 911 GT3 RS |
| `14% → 22%` | **Monochrome LED Awakening** | Breathing close-up pull-back (`1.56× → 1.00×`) onto pure white/silver 4-point blinking HD Matrix headlights with vertical needle glints |
| `22% → 44%` | **360° Studio Turntable** | Smooth 8-angle orbit (`0° → 360°`) on a double counter-rotating `911` ellipse with black-glass reflection and overhead softbox sweep |
| `44% → 72%` | **Night Highway & Bullet-Time** | Extended side-profile run with monochrome `---911>` speed blades, overhead tunnel strobes, white headlight cone, red-hot ceramic brake rotors, Sport Plus shift-light bar, PDK upshift punch, **`0.16×` bullet-time**, and fiery spark-colored exhaust bursts |
| `72% → 86%` | **180° Rear-Chase Pull-Away** | Centered dead-rear widebody 911 with pixel-verified `r=54` crimson LED lightbar, wet-asphalt mirror smear, receding `1/z` tunnel ceiling ribs, crimson `*` cat's-eyes, and twin asymmetric fiery exhaust spark plumes |
| `86% → 100%` | **End-Card Finale** | Slow push-in onto **`RAVICHANDRAA 911`** with brushed-platinum specular sweep, expanding editorial bars, ambient motes, and winking monochrome GT3 eyes |

---

## Controls

| Action | Behavior |
| --- | --- |
| **Scroll** (wheel / trackpad) | Scrub smoothly through the entire film |
| **Hold `↓` (Down Arrow)** | Continuous **`8.5s`** forward run (`↑` rewinds) |
| **Click `3px` bottom-right dot** | Hands-free **`18s`** autonomous commercial spot with time-dilated slow-motion pacing |
| **Click anywhere** | Trigger a manual PDLS headlight blink |

### Direct Scene Links

Jump directly to any moment using `?p=<0.0..1.0>`:
- Front GT3 Eyes: [`?p=0.19`](https://ravichandraa0011.github.io/911/?p=0.19)
- Highway Bullet-Time: [`?p=0.618`](https://ravichandraa0011.github.io/911/?p=0.618)
- 180° Rear-Chase Glide: [`?p=0.79`](https://ravichandraa0011.github.io/911/?p=0.79)
- End-Card Finale: [`?p=0.96`](https://ravichandraa0011.github.io/911/?p=0.96)

---

## Technical Highlights

- **Pure-Glyph Purity Guarantee** — Verified in CI on every push: `RAMP` (`" .',:;-~=+<>!?/()[]19#%@"`) and `STORM_CHARS` (`"911911911911!>=<*#"`) contain zero alphabetic characters, and the renderer uses zero `createRadialGradient`, `createLinearGradient`, `createPattern`, `quadraticCurveTo`, `ctx.stroke(`, or `ctx.arc(` calls.
- **HD `360 × 120` Leica Monochrom + Sobel-Lite Rim Sharpness** — `43,200` native-DPI cells with `4×4` Bayer ordered micro-dither, real-time edge-gradient boost, pure obsidian/silver palette with Porsche red strictly on the rear `r = 54` LED lightbar, ceramic brake rotors, redline ticks, and `911` badge, plus fiery spark-colored exhaust overrun glyphs.
- **Time-Dilated Physics & Optional Flat-6 Audio** — Accumulated `roadDist`, `wheelAng`, `chaseDist`, and `rainDist` integrate against `timeScale` for seamless slow-motion ramps; dual-voice synthesized Flat-6 rumble + overrun crackle unlocks strictly on user click/keypress.
- **Zero Dependencies** — Everything needed to run lives inside a single self-contained [`index.html`](index.html) (`assets/` is used solely for README showcase previews).

---

## Run Locally

Open [`index.html`](index.html) directly in any modern browser — no build step required:

```bash
git clone https://github.com/ravichandraa0011/911.git
cd 911
python -m http.server 8000
```

Then visit `http://localhost:8000`.

---

## Repository Structure

```text
.
├── .github/
│   ├── ISSUE_TEMPLATE/     # Bug report & feature request templates
│   ├── workflows/ci.yml    # Automated JS syntax & pure-glyph CI audit
│   └── PULL_REQUEST_TEMPLATE.md
├── assets/                 # README showcase previews (not loaded by index.html)
├── docs/                   # Design specs & implementation plans
├── CHANGELOG.md            # Release history (Keep a Changelog)
├── index.html              # Complete self-contained application
├── LICENSE                 # MIT License
├── PROMPT.md               # Creative prompt notes
└── README.md
```

---

## Contributing

Issues and pull requests are welcome! Please read the PR checklist and keep `index.html` zero-dependency and pure-glyph (CI checks both automatically).

## License

Licensed under the [MIT License](LICENSE) © 2026 [ravichandraa0011](https://github.com/ravichandraa0011).
