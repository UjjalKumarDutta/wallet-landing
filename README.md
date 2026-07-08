Wallet — SaaS Landing Page (Static HTML/CSS)

A static, desktop-only rebuild of the "Wallet" SaaS landing page design, built with
plain HTML, CSS and a small amount of vanilla JavaScript for micro-interactions.
No build tools or frameworks required — it's ready to deploy as-is.

Live demo: https://wallet-landing-demo.vercel.app/ 
Source repo: https://github.com/UjjalKumarDutta/wallet-landing.git 

Project structure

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

Design notes


Typography: "Baloo 2" for display/headings (rounded, chunky, matches the
template's character) paired with "Inter" for body copy — loaded from Google Fonts.
Color tokens: all colors are defined once as CSS custom properties in
:root (--bg, --purple, --yellow, --cream, --mint, etc.) so the
palette can be changed from a single place.
Charts: the donut/line/area charts in the hero and dashboard mockup are
built with CSS (conic-gradient + mask) and inline SVG paths — no chart
library or images needed, and they animate in on load/scroll.
Layout: desktop-first, built to a 1180px content container as requested
in the brief (only the desktop version was in scope). A small notice appears
under 1024px to flag that the layout targets desktop viewports.


Micro-interactions included


Sticky header that gains a shadow/blur once the page is scrolled.
Scroll-triggered fade/slide-in reveals on each major section (IntersectionObserver).
Animated donut, line and area charts (draw-in / grow-in on load).
Button hover/active states (lift + shadow) on all CTAs.
Feature icon hover lift.
Newsletter form with inline validation feedback (no backend — front-end only).
Smooth scrolling for in-page anchor links.
prefers-reduced-motion is respected — all animation is disabled for users
who request reduced motion.


Running locally

No build step needed. Just open index.html in a browser, or serve the folder:

bash npx serve .

Deploying to Vercel (GitHub import — the method used for this project)


Push the project to GitHub:


bash   cd wallet-landing
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/UjjalKumarDutta/wallet-landing.git
   git push -u origin main


Go to vercel.com → Add New... → Project.
Click Import next to the GitHub repository (authorize Vercel's GitHub
access the first time you do this).
Framework Preset: leave it on "Other" — this is a static site, so no
build command is needed and the output directory is the project root (.).
Click Deploy.

Accessibility


Semantic landmarks (header, main, nav, footer, blockquote).
Skip-to-content link for keyboard users.
Visible focus states on interactive elements.
Decorative SVGs/icons marked aria-hidden; meaningful icons have aria-label.