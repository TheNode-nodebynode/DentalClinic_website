# DentalClinic_website — SmileClinic

SmileClinic is a modern dental clinic website based in **Shivajinagar, Pune, India**, paired with **Maya** (a Gemini Live voice receptionist) and a protected front-desk admin dashboard.

- **Clinic:** SmileClinic
- **Address:** 142 FC Road, Shivajinagar, Pune, Maharashtra 411005
- **Branches:** Shivajinagar · Kothrud · Baner (Pune)
- **Phone / WhatsApp:** +91 77000 99914
- **Email:** smiledental@gmail.com
- **Hours:** Mon–Fri 9:30 AM – 8:00 PM · Sat–Sun 10:00 AM – 5:00 PM (IST)
- **Repository:** https://github.com/TheNode-nodebynode/DentalClinic_website

## Run locally

```bash
npm install
npm run build
npm start
```

- **Public site:** http://127.0.0.1:8787
- **Blue theme variant:** http://127.0.0.1:8787/variant-blue/
- **Admin desk:** http://127.0.0.1:8787/admin  
  Credentials come from `.env` (`ADMIN_USER` / `ADMIN_PASSWORD`).

The bottom-right glowing orb launches Maya. Allow the microphone to start a voice call, ask about treatments, or book a walk-in appointment in IST (`Asia/Kolkata`).

## Environment variables

Create a `.env` file (never commit it) with your own credentials:

```env
GEMINI_API_KEY=...
CAL_API_KEY=...
CAL_EVENT_TYPE_ID=...
CAL_TIMEZONE=Asia/Kolkata
ADMIN_USER=admin
ADMIN_PASSWORD=...
SESSION_SECRET=...
CLINIC_NAME=SmileClinic
CLINIC_PHONE=+91 77000 99914
CLINIC_EMAIL=smiledental@gmail.com
```

## Deploy

- **Static frontend:** Deploy the root HTML/CSS/JS/assets to GitHub Pages, Netlify, or Vercel. Booking buttons currently open WhatsApp (`+91 77000 99914`); replace the WhatsApp URLs if you connect a custom Cal.com link.
- **Full runtime (voice + admin):** Deploy with the included `Dockerfile` (or `render.yaml`) on a Node host that supports WebSockets and mount a persistent volume at `/app/data` to keep call transcripts and recordings.
  If hosting frontend and backend separately, set `window.MOLA_BACKEND` in `assets/js/backend-url.js` to your backend URL.
