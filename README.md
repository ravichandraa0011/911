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
      <br /><sub><b>3D Showroom Turntable (<code>?p=0.33</code>)</b> — Rotating double-ring ellipse platform with GT-Silver metallic shading &amp; 3-layer LED lightbar</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/highway-bullettime.png" alt="Highway bullet-time slow motion run" />
      <br /><sub><b>Highway Bullet-Time (<code>?p=0.62</code>)</b> — <code>0.16×</code> slow-mo, motion-echo trails, suspension bridge, tire spray &amp; live <code>911</code> RPM bar</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/rear-chase.png" alt="180° dead-rear widebody chase on 3D 1/z highway" />
      <br /><sub><b>3D 180° Rear-Chase Glide (<code>?p=0.79</code>)</b> — True <code>1/z</code> perspective highway, overhead gantry arches, wet-asphalt reflection &amp; diffuser sparks</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/finale-endcard.png" alt="RAVICHANDRAA 911 end-card finale" />
      <br /><sub><b>Grand End-Card (<code>?p=0.95</code>)</b> — <code>RAVICHANDRAA 911</code> glyph matrix over winking GT3 eyes with sweeping crimson flare</sub>
    </td>
  </tr>
</table>

---

## Scene Timeline

| Progress | Act | Highlights |
| :---: | --- | --- |
| `0% → 14%` | **Ignition & Storm Assembly** | Crimson `---===19*91===---` pulse slit erupts into a chaotic special-character snowstorm that snaps via staggered `easeOutCubic` flight into the front 911 GT3 |
| `14% → 22%` | **PDLS Awakening** | Extreme close-up pull-back (`1.58× → 1.02×`) on the blinking headlight eyes with slow-motion flare breathing |
| `22% → 44%` | **360° Studio Turntable** | Smooth 8-angle orbit (`0° → 45° → 90° → 135° → 180° → 225° → 270° → 315° → 360°`) with dolly-breath zoom |
| `44% → 72%` | **Night Highway & Bullet-Time** | Extended side-profile run featuring a distant suspension bridge, parallax city skyline, `9=1` tunnel ribs, diagonal `/` rain, wet-asphalt reflection, motion-echo afterimages, tire water-spray rooster-tails, upshift kicks, and a **`0.16×` bullet-time slow-motion beat** (`59% → 65%`) |
| `72% → 86%` | **180° Rear-Chase Pull-Away** | Centered dead-rear widebody 911 on a 3-lane perspective highway (`=911=` → `==911==` → `===911===`), receding light poles, twin diffuser exhaust sparks, `~` heat shimmer, lightbar scan pulse, and slow-motion glide (`77% → 81%`) |
| `86% → 100%` | **End-Card Finale** | Slow push-in onto **`RAVICHANDRAA 911`** with ambient drifting dust motes, expanding crimson framing lines, and winking GT3 eyes |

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
- Front GT3 Eyes: [`?p=0.175`](https://ravichandraa0011.github.io/911/?p=0.175)
- Highway Bullet-Time: [`?p=0.62`](https://ravichandraa0011.github.io/911/?p=0.62)
- 180° Rear-Chase Glide: [`?p=0.79`](https://ravichandraa0011.github.io/911/?p=0.79)
- End-Card Finale: [`?p=0.95`](https://ravichandraa0011.github.io/911/?p=0.95)

---

## Technical Highlights

- **Pure-Glyph Purity Guarantee** — Verified in CI on every push: `RAMP` (`" .',:;-~=+<>!?/()[]19#%@"`) and `STORM_CHARS` (`".:-=+*#%@91"`) contain zero alphabetic characters, and the renderer uses zero `createRadialGradient`, `createLinearGradient`, `createPattern`, `quadraticCurveTo`, `ctx.stroke(`, or `ctx.arc(` calls.
- **HD `360 × 120` Leica Micro-ASCII** — `43,200` native-DPI cells (`2.25×` higher resolution) with `4×4` Bayer ordered micro-dither for silky photographic 3D shading and zero horizontal zebra banding, plus exact pixel-verified Porsche LED lightbar (`r = 54`) and quad-LED PDLS headlight domes.
- **Time-Dilated Physics** — Accumulated `roadDist`, `wheelAng`, `chaseDist`, and `rainDist` integrate against `timeScale` for seamless slow-motion ramps with zero phase jumps.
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
