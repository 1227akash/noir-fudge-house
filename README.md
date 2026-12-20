# Noir & Co — Midnight Fudge

A scroll-driven, single-page editorial experience for **Noir & Co — Fudge House**, featuring a fixed full-screen stage, WebGL green-screen video keying, spring-damped scroll choreography, and an interactive Menu, Bakery, Gifts, Visit, and Log In drawer.

## Overview

- **Scroll-Driven Story**: Scrolling drives a critically damped spring timeline (reel frames `7` to `141`) that slides four themed sections (`Cream`, `Wine`, `Cocoa`, `Berry`), animates letter-by-letter typography, draws SVG leader lines, and scrubs a 25 fps WebGL-keyed video.
- **Interactive Drawer**:
  - **Menu**: 8 curated fudge & dessert items with photography, pricing, and a live bag counter.
  - **Bakery**: Cast-iron craft story, slow-churned ice cream, and flagship kitchen details.
  - **Gifts**: 4 keepsake packaging options with a handwritten gift-note field.
  - **Visit**: SoHo, New York location, opening hours, and counter pickup info.
  - **Log In / Sign Up**: Editorial authentication form with live validation.
- **Self-Contained**: All fonts (`Libre Caslon Text`, `Playfair Display`, `Pinyon Script`, `Inter`) are embedded as base64 `woff2` data URIs in `index.html`.

## Security & Deployment

- `_headers`: Strict CSP, HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, and `Permissions-Policy`.
- `.nojekyll`: Ready for GitHub Pages deployment.
- `SECURITY.md`: Security policy and vulnerability reporting guidelines.

---

*Made by Akash*
