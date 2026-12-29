# SmileClinic — AGENTS.md

## Goal
Ship the SmileClinic (Shivajinagar, Pune) website with Maya voice booking (IST / `Asia/Kolkata`) and an admin transcript desk.

## Stack
Static HTML + Express + Gemini Live WebSocket proxy + Cal.com v2 + Vite/React widget & admin.

## Folder structure
- `index.html` and siblings — public SmileClinic site (teal theme)
- `variant-blue/` — alternate blue theme variant with identical Indian content
- `assets/js/mola-widget.js` — built voice bubble
- `server/` — API, Cal.com, Gemini proxy
- `src/widget/` — React IIFE widget
- `src/admin/` — desk UI
- `src/components/ui/voice-powered-orb.tsx` — orb

## Deploy
`npm run build && npm start` (port 8787)

## Project rules
- Do not rebuild the marketing site in React
- Do not alter the site design when updating content
- Keep secrets in `.env`
- Maya books only real Cal.com slots when configured
