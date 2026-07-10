# CRM Dental — Clinic desk

Mobile-friendly front-desk app for dental clinics: patients, today board, bookings, payments, and visit workflow.

Built with **React 19**, **Vite**, and **TypeScript**. Connects to the Kaana WhatsApp/API backend for auth, appointments, and payments.

## Local dev

```bash
npm install
cp .env.example .env
npm run dev
```

Open **http://localhost:5185** (defaults to tenant `dentacare`).

The dev server proxies `/api` to `http://localhost:3002`. Start the API (`botiq-whatsapp-server`) separately for full functionality.

## Environment

| Variable | Purpose |
|----------|---------|
| `VITE_TENANT_SLUG` | Default clinic tenant (e.g. `dentacare`) |
| `VITE_WHATSAPP_API` | API base URL (production: `https://api.kaana.in/api`) |

See `.env.example` for optional Firebase overrides.

## Build & deploy

```bash
npm run build
```

Docker (Cloud Run):

```bash
docker build \
  --build-arg VITE_WHATSAPP_API=https://api.kaana.in/api \
  --build-arg VITE_PLATFORM_URL=https://app.kaana.in \
  -t clinic-crm .
```

## Demo tenant (Denta Care)

| Field | Value |
|-------|-------|
| Email | `ajitdentacare@gmail.com` |
| Password | `Dentacare@123` |

Production desk: **https://kaana-clinic-wtba53dhka-el.a.run.app/?tenant=dentacare**
