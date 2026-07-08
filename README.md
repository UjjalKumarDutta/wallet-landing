# Wallet — SaaS Landing Page (Static HTML/CSS)

A static, desktop-only rebuild of the "Wallet" SaaS landing page design, built with
plain HTML, CSS and a small amount of vanilla JavaScript for micro-interactions.
No build tools or frameworks required — it's ready to deploy as-is.

## Project structure

```
wallet-landing/
├── index.html          # Page markup (semantic sections: header, hero, logos,
│                        # dashboard showcase, features, testimonial, CTA, footer)
├── css/
│   └── style.css        # All styling: design tokens (CSS custom properties),
│                        # layout, components, charts, animations
├── js/
│   └── main.js          # Scroll-reveal animations, sticky header state,
│                        # newsletter form handling, smooth-scroll anchors
└── README.md
```

## Design notes

- **Typography:** "Baloo 2" for display/headings (rounded, chunky, matches the
  template's character) paired with "Inter" for body copy — loaded from Google Fonts.
- **Color tokens:** all colors are defined once as CSS custom properties in
  `:root` (`--bg`, `--purple`, `--yellow`, `--cream`, `--mint`, etc.) so the
  palette can be changed from a single place.
- **Charts:** the donut/line/area charts in the hero and dashboard mockup are
  built with CSS (`conic-gradient` + `mask`) and inline SVG paths — no chart
  library or images needed, and they animate in on load/scroll.
- **Layout:** desktop-first, built to a 1180px content container as requested
  in the brief (only the desktop version was in scope). A small notice appears
  under 1024px to flag that the layout targets desktop viewports.

## Micro-interactions included

- Sticky header that gains a shadow/blur once the page is scrolled.
- Scroll-triggered fade/slide-in reveals on each major section (IntersectionObserver).
- Animated donut, line and area charts (draw-in / grow-in on load).
- Button hover/active states (lift + shadow) on all CTAs.
- Feature icon hover lift.
- Newsletter form with inline validation feedback (no backend — front-end only).
- Smooth scrolling for in-page anchor links.
- `prefers-reduced-motion` is respected — all animation is disabled for users
  who request reduced motion.

## Running locally

No build step needed. Just open `index.html` in a browser, or serve the folder:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Deploying to Vercel

1. Push this folder to a GitHub repo (or drag-and-drop deploy on vercel.com).
2. In Vercel: **New Project → Import** the repo.
3. Framework preset: **Other** (static site) — no build command needed,
   output directory is the project root.
4. Deploy, then use the generated `*.vercel.app` URL for submission.

## Accessibility

- Semantic landmarks (`header`, `main`, `nav`, `footer`, `blockquote`).
- Skip-to-content link for keyboard users.
- Visible focus states on interactive elements.
- Decorative SVGs/icons marked `aria-hidden`; meaningful icons have `aria-label`.
