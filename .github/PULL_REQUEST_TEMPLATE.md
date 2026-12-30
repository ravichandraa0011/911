## Summary
Describe what changed and why.

## Checklist
- [ ] Single-file `index.html` remains zero-dependency (no external images/CDNs)
- [ ] All car/effect glyphs remain strictly special characters + `9`/`1`
- [ ] No forbidden canvas primitives (`createRadialGradient`, `createLinearGradient`, `createPattern`, `quadraticCurveTo`, `ctx.stroke(`, `ctx.arc(`)
- [ ] Verified visually in a browser at key progress stops (`?p=0.175`, `?p=0.62`, `?p=0.79`, `?p=0.95`)
