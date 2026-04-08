# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

MoyoLink is a mobile-first landing page for a VoIP telecommunications service offering international calls with up to 90% savings. It is a static site with no build system or backend.

## Tech Stack

- **HTML5** (`index.html` — single-page, ~1,765 lines)
- **CSS3** (`styles.css` — custom animations, dark mode, glass morphism)
- **Vanilla JavaScript** (inline in `index.html` — no frameworks)
- **Tailwind CSS** via CDN (`https://cdn.tailwindcss.com`)
- **Google Fonts** (Inter)

## Running Locally

```bash
python3 -m http.server 8000
# or
npx http-server
```

No build step, no package manager, no dependencies to install.

## Architecture

Everything lives in a single `index.html` with companion `styles.css`:

- **Navbar**: Fixed, responsive with hamburger menu, dark mode toggle, language selector (EN/FR with localStorage persistence)
- **Hero**: Animated phone mockup, CTA buttons for App Store/Google Play, trust indicators
- **Sections**: Pricing, Contact, Download — navigated via smooth-scrolling anchor links

### JavaScript Features (inline in index.html)
- Mobile menu toggle
- Dark mode with system preference detection and localStorage
- Language selector with localStorage persistence
- Scroll-based navbar shadow effect
- Smooth scroll navigation

### CSS (styles.css)
- CSS variables for primary colors (`#3ABEF1`)
- Animations: float, pulse-glow, shimmer, equalizer, slide-in
- Glass morphism and gradient utilities
- Mobile breakpoint at 768px disables heavy animations
- Custom scrollbar styling

## Deployment

Static file hosting — upload `index.html`, `styles.css`, and `moyolink-icon.png` to any web server (Vercel, Netlify, S3, etc.).

## External Service

Production domain is `moyolink.alcall.net` (WebFetch permission configured in `.claude/settings.local.json`).
