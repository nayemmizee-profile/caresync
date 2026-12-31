# CareSync — Next-Gen Telehealth & Specialist Care Booking Platform

CareSync is a full-stack, role-based healthcare booking platform. Patients discover **verified** specialists, book guaranteed in-person or online slots, pay securely with **Stripe**, and receive prescriptions and PDF receipts. Doctors (Operators) manage profiles, slots, patient queues and earnings analytics. Admins verify doctors, manage users and audit all transactions. **Dr. Cure**, the AI health assistant, gives cautious triage guidance and recommends the right department and specialists.

**Stack:** Next.js 15 (App Router, TypeScript) · Express.js API with **Better Auth (MongoDB adapter) running in the API server** (Next.js only calls it as a client — no auth handlers in Next) · MongoDB Atlas · Stripe Checkout · Google Gemini via `@google/genai` (Dr. Cure; optional, rule-based fallback) · Lucide icons · Sonner toasts · jsPDF receipts

## Live deployment
- **Live site:** https://caresync-health.vercel.app _(add your deployed URL here)_
- Client (Vercel) and API (Render/Vercel) are separate apps — see Deployment below.

## Test credentials
Create all three with one command while the API server is running (see Local setup):

| Role | Email | Password |
|---|---|---|
| Admin | `admin@caresync.com` | `Admin@1234` |
| Doctor / Operator | `doctor@caresync.com` | `Doctor@123` |
| Patient | `patient@caresync.com` | `Patient@123` |

The login page also has tap-to-fill demo buttons. The seed script also creates 12 catalogue specialists (6 departments) with bookable slots and 2 pending doctor applications for the Admin verification queue.

## Local setup

### 1. MongoDB Atlas (recommended)
1. Create a free cluster at [cloud.mongodb.com](https://cloud.mongodb.com), create a database user, and allow your IP (Network Access → `0.0.0.0/0` for coursework demos).
2. Copy the connection string into the **server's** env (`CareSync`, exact case — MongoDB names are case-sensitive) — Better Auth runs in the Express API and stores users/sessions there; the Next.js client holds no database credentials or auth secrets.
3. For offline development you can instead run a local MongoDB on `mongodb://127.0.0.1:27017/CareSync` (the committed `.env.local` defaults already point there).

### 2. Environment files
```bash
cp client/.env.example client/.env.local   # fill NEXT_PUBLIC_API_URL (Express API origin; auth base URL defaults to it)
cp server/.env.example server/.env         # fill MONGODB_URI, BETTER_AUTH_SECRET (32+ chars), BETTER_AUTH_URL, CLIENT_URL
```
All secrets (DB URI, auth secret, Stripe keys, Gemini key, ImgBB key) stay in env files only — never commit them.

### 3. Install & run
```bash
npm install          # installs root tools + client + server
npm run dev          # frontend only; run from repository root
npx nodemon index.js # API only; run from server/
npm run seed:users   # creates catalogue doctors, demo slots and the 3 accounts above
```
Open http://localhost:3000 . Registering works too (Patient or Doctor/Operator, min. 6-char password with upper + lower case). Self-registering as `admin` is blocked server-side; admins are promoted via the seed script or the Admin dashboard.

### Optional integrations (everything works without them)
| Key | Where | Effect |
|---|---|---|
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` (server/.env) | Real Stripe Checkout + webhook confirmation. Without a key the UI offers a clearly-labelled demo payment and says so. |
| `GOOGLE_AI_API_KEY` (server/.env; `GEMINI_API_KEY` also accepted) | Live **Dr. Cure** replies via the official `@google/genai` SDK. Model from `GEMINI_MODEL` (default `gemini-3.5-flash-lite`, with built-in fallbacks). Without it, a rule-based triage engine still recommends departments + specialists — the chat endpoint never returns 500 because of an AI failure. |
| `GOOGLE_CLIENT_ID/SECRET` (server/.env) | Google sign-in button (handled by BetterAuth in the API server). |
| `NEXT_PUBLIC_IMGBB_API_KEY` (client/.env.local) | Direct photo upload on the Profile page (ImgBB); otherwise paste an image URL. |

## Key features
- **Auth:** Better Auth email/password + Google OAuth, roles (`patient` / `operator` / `admin`), session-guarded dashboards that survive reloads, avatar/name/role dropdown.
- **Patients:** specialist search (department, city, min/max fee, sort) with server pagination, doctor profiles with live slots, booking with symptoms note, Stripe payment, cancel pending appointments, rate completed visits, payment history with **downloadable PDF receipts**, saved specialists (bookmarks).
- **Operators:** specialist profile submission & editing (pending → admin-verified), slot create/edit/delete with **overlap prevention**, patient queue (start/complete visits, digital prescriptions, notes), MongoDB aggregation analytics (revenue, monthly volume, average rating).
- **Admins:** doctor verification queue (approve/reject/suspend/reactivate), user role management, platform revenue & top-specialty aggregation, full transaction audit, support-ticket inbox.
- **Dr. Cure (AI assistant):** chat UI with quick symptom chips and conversation history, live Google Gemini replies when `GOOGLE_AI_API_KEY` is set (rule-based fallback otherwise — never a 500), urgent-symptom escalation to emergency care, recommended department + matching real specialists, visible safety disclaimer.
- **Extras:** dark/light theme toggle (persisted), toast notifications everywhere (no browser `alert()`), About / Contact (tickets, hotlines, map) / How It Works pages, custom 404, `/success` `/fail` `/cancel` payment callbacks.

## How the 4 mandatory challenges are implemented
1. **Aggregation pipeline** — `GET /api/analytics/operator` uses `$match → $group (by month, totals, avg rating) → $project`; admin overview aggregates revenue, statuses and top specialties the same way.
2. **Slot collision / double-booking** — slot creation checks true time **overlap** per doctor/day (not just identical times); booking re-checks for an existing Pending/Confirmed/In-Progress appointment at that doctor+date+time and returns `409`.
3. **Role-based token middleware** — every protected route runs `requireAuth(roles)`, validating the Better Auth session cookie server-side and returning `401` (unauthenticated) / `403` (wrong role).
4. **Compound query + pagination** — `GET /api/doctors` combines specialty, location, keyword `$or` search and fee range with sorting and `.skip()/.limit()` pagination (`total`, `page`, `pages` in the response).

## Project structure
```
Assignment__10/
├── client/   Next.js app (dashboards, pages; auth client only — BetterAuth lives in the API)
├── server/   Express API (src/index.js) + scripts/seed-users.mjs
└── package.json  (concurrently runs both)
```
Client and server are independent Git repositories so each can be pushed to its own GitHub repo.

## Deployment notes
- **Client → Vercel:** set only `NEXT_PUBLIC_API_URL` (public API URL) and optionally `NEXT_PUBLIC_AUTH_URL` (same API origin, if auth is hosted separately). The client deployment needs **no** MongoDB URI and **no** auth secret — and there are no Next.js auth routes.
- **Server → Render (or Vercel):** set `MONGODB_URI`, `MONGODB_DB=CareSync`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL` (this API's own public URL), `CLIENT_URL` (deployed client origin, comma-separated for multiple — used for CORS + BetterAuth trusted origins), `JWT_SECRET`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` (webhook → `https://<api>/api/payments/webhook`). Redeploy after changing env vars. The seed accounts live in this server's MongoDB — if you point it at a fresh cluster, re-run `npm run seed:users` against the deployed API.
- Stripe success redirects return to `/dashboard/patient?payment=success&session_id=…`, which verifies the session server-side; `/success`, `/fail`, `/cancel` routes also forward there. Refreshing any private route keeps the session (cookie-based Better Auth).

## Scripts
| Command | Purpose |
|---|---|
| `npm run dev` | Run client + API together |
| `npm run build` | Production-build the client |
| `npm run seed:users` | Seed catalogue doctors/slots + demo Admin/Doctor/Patient |
