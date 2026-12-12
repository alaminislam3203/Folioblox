<div align="center">

# 🧱 Folioblox®

**A modern, responsive brand designer portfolio website featuring interactive 3D showcases, case study pages, smooth scroll-reveal animations, and a clean editorial layout.**

[![Live on GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-181717?style=for-the-badge&logo=github)](https://alaminislam3203.github.io/Folioblox/)
[![Live on Vercel](https://img.shields.io/badge/Vercel-Live-000000?style=for-the-badge&logo=vercel)](https://folioblox-kappa.vercel.app/)

</div>

---

## 🌐 Live Demo

| Platform | Link |
|----------|------|
| 🐙 GitHub Pages | [alaminislam3203.github.io/Folioblox](https://alaminislam3203.github.io/Folioblox/) |
| ▲ Vercel | [folioblox-kappa.vercel.app](https://folioblox-kappa.vercel.app/) |

---

## 📖 Project Overview

**Folioblox®** is a multi-page static portfolio website built with semantic HTML5, custom CSS3, and vanilla JavaScript. Designed for a brand and product designer (**Dominic Wagner**), it showcases brand identity, packaging, 3D design, and creative direction work through alternating featured case studies, an interactive 3D curved arc gallery, pricing tiers, and dedicated project detail pages.

---

## ✨ Key Features

- **Responsive Header & Mobile Navigation** — Clean navbar with active-page indicators, primary CTA, and a mobile toggle menu (`#mobileToggle`) with outside-click and link-click auto-close.
- **3D Curved Arc Showcase Carousel (`index.html`)** — 12-card 3D rotating gallery powered by `requestAnimationFrame` with smooth continuous rotation plus mouse and touch drag support.
- **Scroll-Reveal Animations** — `IntersectionObserver`-based reveal transitions (`.reveal`) with staggered delays across sections and a fallback for older browsers.
- **Infinite Client Logos Marquee** — Seamless dual-track CSS marquee displaying brand badges.
- **Interactive 5-Step Process & FAQ Accordion** — Hover-activated process rows (`Discovery` → `Ongoing Support`) and expandable FAQ items.
- **Dedicated Case Study Pages (`projects/*.html`)** — 6 full project case studies: *Dream Area*, *Orange Blox*, *Nova Scene*, *Liquid*, *Fluid Shapes*, and *Arched Pink*.
- **Interactive Contact Form (`contact.html`)** — Client-side form handling with loading state, form reset, and confirmation feedback.
- **Adaptive Favicons & Local Typography** — Light/dark `prefers-color-scheme` favicons, Apple touch icon, and local **Exo 2** & **Inter** web fonts.

---

## 🛠️ Tech Stack

- **Markup:** HTML5 (with Open Graph meta tags)
- **Styling:** Custom CSS3 (`public/css/style.css`)
- **Typography:** Local **Exo 2** (`.otf`) & **Inter** (`.woff2`) fonts (`public/fonts/`)
- **Scripting:** Vanilla JavaScript (`public/js/main.js`)
- **Media:** Optimized PNG/WebP imagery (`public/images/`) and looping MP4 video (`public/videos/live-video-1.mp4`)

---

## 📁 Project Structure

```text
Folioblox/
├── index.html                    # Home page (hero, marquee, bento, featured projects, 3D carousel, pricing, FAQ)
├── about.html                    # Designer bio, philosophy, and recent collaborations
├── projects.html                 # Selected work portfolio grid (6 projects)
├── contact.html                  # Contact details and interactive inquiry form
├── projects/
│   ├── dream-area.html           # Case study: Dream Area (Brand Identity Design)
│   ├── orange-blox.html          # Case study: Orange Blox (Packaging & 3D)
│   ├── nova-scene.html           # Case study: Nova Scene (Brand Strategy)
│   ├── liquid.html               # Case study: Liquid (Creative Direction)
│   ├── fluid-shapes.html         # Case study: Fluid Shapes (Visual Identity)
│   └── arched-pink.html          # Case study: Arched Pink (Digital & Print)
└── public/
    ├── css/
    │   └── style.css             # Complete custom stylesheet, font-face rules, animations & responsive styles
    ├── js/
    │   └── main.js               # Mobile menu, IntersectionObserver, FAQ, process hover, 3D carousel & form logic
    ├── fonts/                    # Local Exo 2 (.otf) and Inter (.woff2) font files
    ├── images/                   # Organized visual assets (about, hero, home, icons, projects)
    └── videos/
        └── live-video-1.mp4      # Looping video featured in the About Me section
```

---

## 🚀 Getting Started

No build tools, bundlers, or package installations are required.

```bash
# Clone the repository
git clone https://github.com/alaminislam3203/Folioblox.git

# Navigate to the project folder
cd Folioblox
```

### Running Locally

- **Option 1 (Direct File):** Open `index.html` directly in your browser.
- **Option 2 (Local Server):** Serve the directory using VS Code **Live Server**, `npx serve .`, or `python -m http.server`.

---

## 📄 License

© 2026 Copyright Folioblox. All rights reserved.
