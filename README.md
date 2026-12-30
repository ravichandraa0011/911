# RAVICHANDRAA 911

A zero-dependency, single-file interactive **Porsche 911** cinematic web experience rendered strictly using **special characters and the digits `9` and `1`** on a high-DPI HTML5 `<canvas>` (`240 × 80` native-DPI monospace grid).

No external images, no CDNs, no frameworks, and zero painted gradients, vector curves, or noise overlays — every car silhouette, lens flare, rain slash, tire spray droplet, suspension bridge, highway lane, lightbar trail, and RPM bar is drawn strictly from pure glyphs (` .:-=+*19#%@` and `.:-=+*#%@91`) on `#000`.

## Preview Sequence

| Progress | Act | Highlights |
| --- | --- | --- |
| `0% → 14%` | **Ignition & Storm Assembly** | Crimson `---===19*91===---` pulse slit erupts into a chaotic special-character snowstorm that snaps via staggered `easeOutCubic` flight into the front 911 GT3 |
| `14% → 22%` | **PDLS Awakening** | Extreme close-up pull-back (`1.58× → 1.02×`) on the blinking headlight eyes with slow-motion flare breathing |
| `22% → 44%` | **360° Studio Turntable** | Smooth 8-angle orbit (`0° → 45° → 90° → 135° → 180° → 225° → 270° → 315° → 360°`) with dolly-breath zoom |
| `44% → 72%` | **Night Highway & Bullet-Time** | Extended side-profile run with distant suspension bridge, parallax city skyline, `9=1` tunnel ribs, diagonal `/` rain, wet-asphalt reflection, motion-echo afterimages, tire water-spray rooster-tails, upshift kicks, and a **`0.16×` bullet-time slow-motion beat** (`59% → 65%`) |
| `72% → 86%` | **180° Rear-Chase Pull-Away** | Clean centered dead-rear widebody 911 on a 3-lane perspective highway (`=911=` → `==911==` → `===911===`), receding light poles, twin diffuser exhaust sparks, `~` heat shimmer, lightbar scan pulse, and slow-motion glide (`77% → 81%`) |
| `86% → 100%` | **End-Card Finale** | Slow push-in onto **`RAVICHANDRAA 911`** with ambient drifting dust motes, expanding crimson framing lines, and winking GT3 eyes |

## Controls

- **Scroll** (mouse wheel / trackpad) — Scrub seamlessly through all scenes
- **Hold `↓` (Down Arrow)** — Smooth `8.5s` forward run (`↑` rewinds)
- **Click the subtle `3px` bottom-right dot** — Hands-free `18s` autonomous commercial run with time-dilated slow-motion pacing
- **Click anywhere** — Trigger a manual headlight blink

## Run Locally

Open `index.html` directly in any modern browser — no build step or server required:

```bash
# Optional local preview server
python -m http.server 8000
```

Then visit `http://localhost:8000`. You can also jump directly to any scene via `?p=<0.0..1.0>` (for example, `index.html?p=0.62` for highway bullet-time or `index.html?p=0.79` for the rear-chase glide).

## Repository Structure

```text
.
├── index.html      # Complete self-contained application (HTML + CSS + JS + embedded luminance frames)
├── PROMPT.md       # Creative prompt & design notes
├── README.md       # Project overview and usage
├── .gitignore
└── docs/           # Design specs & implementation plans
```

## License

All rights reserved © `ravichandraa0011`.
