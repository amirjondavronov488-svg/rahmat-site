# Family Guest House Rahmat — Bukhara

Multilingual (`EN` / `RU` / `UZ`) single-page boutique hospitality landing page for **Family Guest House Rahmat** in Old City Bukhara (`2 Xodja Gulrez, Bukhara, Uzbekistan`).

## Features

- **Instant Multilingual Switcher (`EN` / `RU` / `UZ`)**: Translates all copy, form placeholders, live stay estimates, confirmation modal, and pre-filled messenger templates with zero page reload.
- **Self-Contained Single File (`index.html`)**: Uses Tailwind CSS via CDN, Google Fonts (`Cormorant Garamond` + `Plus Jakarta Sans`), and embedded optimized photography.
- **Direct Booking Engine**: Interactive date selection, guest counter, room selector (`Standard Double`, `Twin Room`, `Family Suite`), live direct-rate calculator, and instant pre-filled booking links for **WhatsApp** and **Telegram** (`+998 91 404 41 92`).

## Deployment (Cloudflare Workers Static Assets)

Configured via [`wrangler.jsonc`](./wrangler.jsonc) targeting the `rahmat-site` Cloudflare Worker:

```bash
npx wrangler deploy
```
