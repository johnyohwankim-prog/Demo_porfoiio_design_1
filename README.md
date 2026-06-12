# John Kim — Regatta Portfolio

A scroll-driven personal portfolio styled as a 1500m rowing regatta, built with
plain HTML, CSS, and JavaScript plus [GSAP](https://gsap.com)
(ScrollTrigger + MotionPathPlugin via CDN).

## How it works

- **About Me hero** — italic *portfolio* kicker above the "John Kim" title; fades
  out as the race begins.
- **The boat** — an eight (8 oars + coxswain) starts at the dock and rows down a
  winding stream as you scroll, following an SVG motion path. The oars stroke
  back and forth in sync with your scrolling.
- **Distance markers** — 1500m → 0m every 300m in the left column.
- **Milestone bubbles** — 2023–2026 stories fade in at each 300m mark and fade
  out as the boat passes.
- **Lane wire** — at ~450m to go, a wire with swaying lane flags 1–6.
- **Warmth** — the background gradually shifts from cool water blue to a deep
  red: the exothermic burn of the final sprint (and the chemistry connection).
- **Finish line** — a checkered banner that wiggles as the boat crosses 0m.
- Respects `prefers-reduced-motion`, and the layout is responsive for both
  mobile and desktop.

## Run it

No build step needed. Either open `index.html` directly, or serve locally:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.
