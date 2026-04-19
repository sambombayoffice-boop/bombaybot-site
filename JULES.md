# BUILDER OF THINGS — Bombay Bot Venture Studio Site

## Overview
Build a premium, multi-tenant venture studio website for **bombaybot.com** — the parent brand "BUILDER OF THINGS" showcasing 9 AI products. Deploy to Firebase Hosting (project: vesper-download).

## Brand Identity
- **Name:** BUILDER OF THINGS (by Bombay Bot)
- **Tagline:** "Building the future, one thing at a time"
- **Vibe:** "Calm AI" — think luxury meets technology. Minimalist, confident, premium.
- **Design Language:** Glassmorphism 2.0, mesh gradients, animated glows, subtle noise texture overlays. Dark mode primary. Transparent/frosted materials. High-energy but controlled.

## The 9 Products
1. **NOAH** — Voice OS for MSMEs (hero product, largest spotlight)
2. **DIRECT'R** — AI video direction
3. **AdMak'r** — AI advertising
4. **CLON'R** — Celebrity AI clones
5. **GIRL FRIDAY** — AI celebrity assistant
6. **TEACH'R** — AI education
7. **AUDISH** — AI casting platform
8. **YARDLY** — AI fabric/textile
9. **QIBLA COMPASS** — Spiritual AI

## Tech Stack
- **Framework:** Next.js 15 (App Router)
- **Styling:** Tailwind CSS v4 + custom design tokens
- **Animation:** Framer Motion
- **Fonts:** Inter (headings), DM Sans (body) — both from Google Fonts
- **Deployment:** Firebase Hosting (SSG/SSR via Cloud Functions or static export)
- **Performance Target:** LCP < 1.2s on mobile

## Site Structure
- `/` — Hero landing with animated product carousel/grid
- `/products/[slug]` — Individual product detail pages (9 pages)
- `/about` — About the studio
- `/contact` — Contact form

## Key Visual Requirements
1. **Hero Section:** Full-viewport with animated gradient mesh background. Large "BUILDER OF THINGS" with glow effect. Subtitle fades in. CTA buttons with glassmorphic borders.
2. **Product Grid:** 3x3 grid (mobile: 1 column). Each card has frosted glass effect, product icon, name, one-liner. NOAH card is 2x size (spans 2 cols). Hover: card lifts with glow halo.
3. **Interactive Voice-Wave Component:** Simulated Gemini 3.1 Flash Lite feedback — translucent, pulsing audio waveform visualization. Use CSS animations + SVG.
4. **Transitions:** Page transitions with Framer Motion (fade + slight vertical shift). Scroll-triggered reveals for sections.
5. **Footer:** Minimal, dark, with social links and "Built with Calm AI" badge.

## Design Tokens
```
colors:
  bg-primary: #0a0a0f
  bg-secondary: #12121a
  bg-glass: rgba(255, 255, 255, 0.05)
  border-glass: rgba(255, 255, 255, 0.1)
  text-primary: #f5f5f7
  text-secondary: #8e8e93
  accent-noah: #6C5CE7
  accent-directr: #00B894
  accent-admakr: #FDCB6E
  accent-clonr: #E17055
  accent-girlfriday: #FD79A8
  accent-teachr: #0984E3
  accent-audish: #00CEC9
  accent-yardly: #E84393
  accent-qibla: #55A3E8

spacing: 8px grid system
border-radius: 16px (cards), 24px (modals), 9999px (pills)
blur: backdrop-blur-xl (20px) for glass effects
```

## Firebase Deployment Config
- Project ID: `vesper-download`
- Hosting target: `bombaybot-site`
- Rewrite all routes to index.html for SPA, or use Next.js SSR adapter
- Headers: Cache static assets 1 year, HTML no-cache

## Performance Requirements
- Static export preferred (next.config: output: 'export')
- All images next/image with priority loading above fold
- Preload critical fonts
- No heavy 3D — CSS/SVG animations only
- Bundle size < 200KB first load JS

## DO NOT
- Use any paid APIs or services
- Add placeholder/lorem ipsum content — use real product descriptions
- Use default Next.js styling or templates
- Add authentication or database features
- Use Three.js or heavy 3D libraries
