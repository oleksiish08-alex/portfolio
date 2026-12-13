# Oleksii Shirokov — portfolio

Static site (Cloudflare Pages). English at `/`, Ukrainian at `/ua/`.
Canonical/OG/sitemap base URL: `BASE` in `tools/build.py` (default `https://oleksii-shirokov-design.pages.dev/`; override with `PORTFOLIO_BASE=https://… python3 tools/build.py`).

## Structure
- `index.html`, `ua/index.html` — home pages (generated)
- `style.css` — design tokens + components (3 themes: Classic = light, Cyber + Golden = dark)
- `js/site.js` — theme, tabs, count-up, lightbox, menu (no dependencies)
- `tools/build.py` — generator; `tools/content/*.json` — all copy (EN/UA) and case-study data
- `sitemap.xml`, `robots.txt` — generated with hreflang alternates

## Editing
1. Change copy in `tools/content/`: `en.base.json` / `ua.base.json` + `new_en.json` / `new_ua.json` (site strings, EN/UA must have the same keys), `home.json` (project cards, achievements, principles, skills — EN and UA), `rotator.json` (contact headlines), `about.json` (About page).
2. Run `python3 tools/build.py` — never edit the generated HTML by hand.

## Project cards
Each card in `home.json` → `projects.<slug>` has: category, platform, context, title, challenge, role, outcome (+ `value`), `kind` (`reported` | `prototype` | `concept`) and link label. Display order and URLs: `PROJECTS` in `tools/build.py`.
Only add a metric (`value`) with `kind: reported` if it is documented; prototypes and concepts must not carry production metrics.
Mobile images: every project image needs `<name>.webp`, `<name>.png` and `<name>-mob.webp` (960×720).

## Theme & language
Language is the URL. Theme is `localStorage` (`theme`, `darkTheme`). They never touch each other.

## Effects (js/effects.js, js/land.js)
All effects are dependency-free and gated by the active theme; touch devices and `prefers-reduced-motion` get native behaviour.
- Light + Gold: image lens on project cards.
- Light: **scaling cursor** (#16A34A dot → larger, #15803D, ripple waves over interactive elements; sits in the browser top layer via a manual popover).
- Gold: **fluid cursor** (WebGL stable-fluids port, scaled-down gold dye + small golden dot; ripple cursor is the fallback when float WebGL is unavailable).
- Contact section (home) and the CTA card on both About pages — one visual per theme, markup from `contact_visual()` in `tools/build.py`:
  Light = dotted Earth globe (land from `js/land.js`, loaded only in Light), Gold = Plasma Ring, Cyber = Globe Mesh (point cloud in a wireframe cage).
- Cyber: smooth cursor follower, yellow slime hover on project cards, flat Flowbite-style underline on the active nav link.
- Project card images use `aspect-ratio: 4 / 3` with `object-fit: cover`.

## Navigation
Header / burger: Work · About · Expertise (scroll-spy covers Design Principles + Skills) · Contact. Footer: Home · Work · Achievements · Design principles · Skills · Availability · About · Contact.
Header logo "OS" → home page; footer logo "OS" → About page. The About CTA headline rotates through the `about` list in `tools/content/rotator.json` every 16 s.
