# The Global 256

[![The Global 256 — World Football Fanbase Index](assets/og_preview.jpg)](https://subhranil0663.github.io/the-global-256/)

An interactive ranking of the world's greatest football fanbases — scored across **358 audited clubs** using matchday voice, unconditional loyalty, hard physical turnout, per-capita civic gravity, and authentic diaspora reach rather than social-media polls.

**Live site:** https://subhranil0663.github.io/the-global-256/  
**Spot a missing turnstile or socio audit?** [Submit a verified source](https://github.com/subhranil0663/the-global-256/issues/new?template=data-correction.yml) for the next edition.

## What is inside

- **3-plane 2.5D parallax cover** with layered crowd and roof-truss depth.
- **Pinned Top 10 horizontal scroll reel** and kinetic floodlight interlude.
- **Interactive Quadrant Atlas** separating *Immortals*, *Pure cauldrons*, *Commercial megabrands*, and *Challengers* with live pillar radar readouts.
- **Drag-to-reveal Club Duel curtain** comparing two fanbases side by side across all five pillars.
- **18-nation radial dial & broadsheet table** covering all 358 evaluated clubs (ranks `#1–#256` plus the bubble field) with CSV export, keyboard navigation (`↑`/`↓`, `Enter`, `R`), and persisted display/accessibility settings.
- **Methodology, Known Structural Limitations, and a collapsible Calibration Changelog** documenting how the formula was refined across five snapshots (`v3.0` → `v3.4`).

## Scoring summary

| Pillar | Weight |
| --- | --- |
| Terrace Index (Matchday Voice & Culture) | 30% |
| Devotion Index (Loyalty & Resilience) | 30% |
| Physical Scale (Audited Attendance & Membership) | 20% |
| Per-Capita Civic Gravity | 10% |
| Authentic Diaspora & Cultural Export | 10% |

All five pillars are z-score standardized (`mean = 70`, `SD = 12`) before weighting, followed by a peer-normalized Safe-Harbor Dead-Bowl Gate and a uniform asymmetric Civic Integrity modifier (`-4` to `+2`).

## Files

- `index.html` — self-contained interactive dashboard (all data embedded)
- `assets/` — local photography, transparent parallax layers (`.jpg` / `.webp`), and `og_preview.jpg` social card
- `DESIGN.md` — design system tokens, typography, and layout specification
- `.github/ISSUE_TEMPLATE/data-correction.yml` — structured form for submitting verified club data updates
- `.nojekyll` — disables Jekyll processing on GitHub Pages
