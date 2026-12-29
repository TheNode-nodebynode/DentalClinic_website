# SmileClinic — project notes

## Overview
**SmileClinic** is a Pune-based dental clinic website (Shivajinagar flagship, plus Kothrud and Baner branches), with a Gemini Live voice receptionist (**Maya**) and a protected front-desk admin console (`/admin`).

- **Repository:** `https://github.com/TheNode-nodebynode/DentalClinic_website`
- **Brand:** SmileClinic
- **Flagship Address:** 142 FC Road, Shivajinagar, Pune, Maharashtra 411005
- **Phone / WhatsApp:** `+91 77000 99914` (`tel:+917700099914`, `https://wa.me/917700099914`)
- **Email:** `smiledental@gmail.com`
- **Timezone / Locale:** `Asia/Kolkata` / `en-IN`
- **Hours:** Mon–Fri 9:30 AM – 8:00 PM, Sat–Sun 10:00 AM – 5:00 PM (IST)

## Structure
- `index.html`, `about.html`, `service.html`, `blog.html` — main pages (teal theme)
- `privacy.html`, `terms.html`, `cookies.html`, `licenses.html`, `404.html` — legal & utility pages
- `variant-blue/` — blue-accent theme variant (exact same SmileClinic Indian content)
- `assets/css/lumora.css` — design system; do not alter styling/layout
- `assets/js/` — animations, jQuery, GSAP, `backend-url.js`, built `mola-widget.js`
- `assets/img/` — clinic photos, `lumora-logo.svg`, `lumora-logo-dark.svg`, `favicon.svg`
- `server/` — Express + WebSocket runtime (Gemini Live bridge, Cal.com v2 integration, cookie-auth admin API)
- `src/widget/` — React IIFE source for `assets/js/mola-widget.js`
- `src/admin/` — React source for `/admin` (`dist/admin`)

## Runtime & Environment
- Full local runtime: `npm install && npm run build && npm start` → `http://127.0.0.1:8787`
- Admin console: `http://127.0.0.1:8787/admin`
- Keep `GEMINI_API_KEY`, `CAL_API_KEY`, `ADMIN_USER`, `ADMIN_PASSWORD`, and `SESSION_SECRET` strictly in `.env` / server-side environment variables.
- Static hosts cannot run the voice proxy or admin API. Mount `/app/data` when deploying via Docker (`Dockerfile` / `render.yaml`) to persist transcripts and recordings.

## Content & Interactions
- Inline image guard SVG fallback uses `"SmileClinic"` with teal gradient at root and blue gradient in `variant-blue/`.
- Reveal engine fades/slides elements via GSAP ScrollTrigger without blur.
- Booking CTAs and the hero callback form open WhatsApp (`+91 77000 99914`) with a prefilled SmileClinic message.
