# Aerowave School Safety Scorecard

A polished, conference‑ready lead‑capture web app. Attendees take a 60‑second school‑safety scorecard on a booth TV/tablet, get an instant readiness score, and claim a branded YETI tumbler. Every submission is stored and viewable in a password‑protected admin dashboard with CSV export.

Built as a single self‑contained static site — **no server or build step required.**

---

## What's in this folder

```
index.html        The entire app (UI + logic)
support.js        Runtime it depends on (load as-is, do not edit)
assets/           Aerowave logo + the two tumbler photos
README.md         This file
```

---

## Deploy to GitHub Pages (≈2 minutes)

1. Create a new GitHub repository (e.g. `aerowave-scorecard`).
2. Upload **everything in this folder** to the repo root (keep `assets/` and `support.js` next to `index.html`).
3. In the repo: **Settings → Pages → Build and deployment → Source: "Deploy from a branch"**, pick `main` / `/root`, **Save**.
4. Wait ~1 minute. Your live URL appears at the top of the Pages settings, e.g.
   `https://<your-org>.github.io/aerowave-scorecard/`
5. Open that URL on the booth device in full‑screen (kiosk) mode.

Works the same on Netlify, Vercel, or any static host — just drop the folder in.

---

## Using it at the conference

- **Attendee flow:** Landing → pick a cup → enter details → 7 questions → score + claim screen.
- **Keyboard (TV + keyboard):** `Enter` starts · `←/→` switch cup on the landing · number keys `1–4` answer each question · `Enter`/`→` next · `←` back.
- **Touchscreen:** every control is tappable too.
- **Booking QR:** the results screen shows a live QR code to
  `https://aerowavetech.com/appointment-gen` for the free 15‑minute coverage verification.

## Admin dashboard

- Click **Admin** (top‑right of the landing) and enter the password.
- **Password:** `aerowave`  ← change this before launch (see Customizing below).
- The dashboard shows all submissions with search, category filters, lead totals, and a "top priorities" chart.

## Where the data lives & how to collect it

Submissions are saved in the **browser's local storage on that device** (private, no external server). To gather leads from the booth:

- **Export CSV** — download a spreadsheet of all leads (name, district, email, mobile, cup, every answer, score, category, timestamp).
- **Backup** — download a `.json` file of all submissions.
- **Import** — load a `.json` backup on another device to **merge** records (deduped by email). Use this to consolidate multiple booth tablets into one master list.
- **Clear** — wipe the device (e.g. when resetting between events).

> Tip: at end of day, hit **Backup** on each booth device, then **Import** them all into one machine for a single combined list, and **Export CSV** for your CRM.

---

## Customizing

Open `index.html` in any editor.

- **Admin password:** search for `'aerowave'` in the logic and replace it with your own.
- **Booking link / QR target:** search for `aerowavetech.com/appointment-gen` (appears in the QR generator and the "BOOK NOW" button).
- **Tumbler photos / logo:** replace the files in `assets/` (keep the same filenames).
- **Questions, answers, scoring:** edit the `QUESTIONS` array in the logic; each answer has a `score` 0–3 (21 points total).
- **Colors:** brand palette is lime `#CBDB2A`, steel `#275674`, navy `#16314A`.

---

© Aerowave Technologies — School Safety Scorecard. Empower You to Protect Others.
