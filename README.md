# Sharad Utsav 2026 — Ticket Booking App

> **Live site:** https://sharad-utsav-booking.da11-ae7.workers.dev/

A full-stack, server-side-rendered ticket-booking application for **Sharad Utsav 2026** — a 5-day Hindu cultural festival held at **Radha Krishna Temple, Allen, Texas** (10–14 November 2026). Built on [Vite Plus / Void](https://voidzero.dev) and deployed to **Cloudflare Workers** with a **D1 SQLite** database.

---

## ✨ Features

| Area | What it does |
|---|---|
| **Multi-step wizard** | Group → Tickets → Extras → Review & Pay → Confirmation |
| **Live pricing** | Server-priced quote synced on every change; displayed in the summary bar |
| **Ticket types** | Day Pass (per day), All-Day Pass, Family Pass (up to 2 adults + 2 children) |
| **Extras** | Dinner plates (per person per day), Garba workshop sessions, Dandiya sticks |
| **Promo codes** | Percent, flat-dollar, and kids-free discount types with expiry & usage caps |
| **Stock control** | Per-item inventory enforced by a `CHECK (remaining >= 0)` DB constraint — no oversells |
| **Idempotency** | Duplicate payment submissions are safely replayed |
| **Accessibility** | Focus management on step transitions, `aria-invalid` on error fields, keyboard-first navigation |
| **SSR + React 19** | Server renders the page shell; React hydrates for a fully interactive wizard |

---

## 🗓️ Festival Details

| | |
|---|---|
| **Event** | Sharad Utsav 2026 |
| **Venue** | Radha Krishna Temple, Allen, Texas |
| **Days** | Tue 10 Nov – Sat 14 Nov 2026 |
| **Garba nights** | Wed 11 Nov & Fri 13 Nov |
| **Currency** | USD |

---

## 🎟️ Ticket & Pricing Catalog

| Item | Price | Notes |
|---|---|---|
| Day Pass – Adult (12+) | \$15 / person-day | Stock: 380 |
| Day Pass – Child (5–11) | \$8 / person-day | Stock: 260 |
| All-Day Pass – Adult | \$60 | Stock: 0 (sold out) |
| All-Day Pass – Child | \$30 | Stock: 140 |
| Family Pass | \$40 / pass-day | ≤ 2 adults + ≤ 2 children; stock: 95 |
| Dinner Plate | \$12 / person-day | Stock: 1,700 |
| Garba Workshop | \$20 / session | Stock: 2 |
| Dandiya Sticks (pair) | \$5 each | Stock: 900 |

> Under-5s (toddlers) enter free and may be added to a Family Pass.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | [Vite Plus / Void](https://voidzero.dev) (`vite-plus` 1.7) |
| **UI** | React 19, TypeScript 7 |
| **Routing & SSR** | Void file-based routes with typed routes |
| **API server** | [Hono](https://hono.dev) 4.x |
| **Validation** | [Zod](https://zod.dev) 4.x |
| **Database** | Cloudflare D1 (SQLite) via Drizzle ORM |
| **Runtime** | Cloudflare Workers (compatibility date 2026-02-24) |
| **Package manager** | pnpm |

---

## 📁 Project Structure

```
.
├── pages/
│   ├── index.tsx            # React page (hydration entry)
│   └── index.server.ts      # SSR head (title, meta)
├── src/
│   ├── App.tsx              # Root wizard component
│   ├── api/
│   │   ├── client.ts        # Typed fetch helpers (quote, catalog, bookings)
│   │   └── schemas.ts       # Shared Zod API response schemas
│   ├── booking/
│   │   ├── machine.ts       # Pure reducer — all state, no I/O
│   │   ├── draftReducer.ts  # Mutable draft (attendees, passes, extras)
│   │   ├── effects.ts       # Side-effect hooks (quote sync, payment, reconnect)
│   │   ├── actions.ts       # Discriminated union of all booking actions
│   │   ├── model.ts         # Step model, helpers, type definitions
│   │   ├── SummaryBar.tsx   # Sticky bottom bar with live total
│   │   └── steps/           # GroupStep, TicketsStep, ExtrasStep, ReviewStep, Confirmation
│   ├── domain/
│   │   ├── catalog.ts       # Festival config, days, item IDs, prices (source of truth)
│   │   ├── types.ts         # Shared types: BookingRequest, Quote, Attendee, PromoResult…
│   │   ├── pricing.ts       # Pure integer-cent pricing & hints (no I/O)
│   │   ├── eligibility.ts   # Booking validation rules (D2–D9 decisions)
│   │   ├── promo.ts         # Promo code evaluation (percent / flat / kids-free)
│   │   └── schema.ts        # Zod schema for BookingRequest
│   ├── server/
│   │   ├── http.ts          # Response helpers (json, errorResponse, readJson)
│   │   ├── catalog.ts       # GET /api/catalog handler
│   │   ├── quote.ts         # validate → promo → price → stock pipeline
│   │   ├── booking.ts       # POST /api/bookings (idempotent, simulated payment)
│   │   ├── payment.ts       # Simulated card processor
│   │   ├── d1-repo.ts       # D1 database adapter (implements Repo)
│   │   ├── repo.ts          # Repo interface + helpers
│   │   ├── stock.ts         # Stock check & error helpers
│   │   ├── reference.ts     # Human-readable booking reference generator
│   │   ├── confirmation.ts  # Confirmation email / view builder
│   │   ├── hash.ts          # Request hash for idempotency
│   │   └── stored.ts        # StoredBooking helpers
│   └── ui/
│       ├── theme.css        # Design tokens & global styles
│       └── components/      # Button, Card, Stepper, Field, Notice, MoneyText, …
├── db/
│   └── schema.ts            # Drizzle D1 schema (inventory, promo_codes, bookings)
├── tests/                   # Vitest unit & integration tests
├── void.config.ts           # Void/Vite Plus config
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** ≥ 20
- **pnpm** ≥ 9

### Install

```bash
pnpm install
```

> `postinstall` runs `void prepare` automatically, which generates types for D1, Queues, and routes.

### Develop

```bash
pnpm dev
```

Starts the Vite Plus dev server with hot module replacement and a local D1 emulator.

### Build

```bash
pnpm build
```

Outputs a Cloudflare Workers bundle to `dist/ssr/` and static assets to `dist/client/`.

### Preview (local Workers emulation)

```bash
pnpm preview
```

### Type-check

```bash
pnpm typecheck
```

### Test

```bash
pnpm test
```

Runs the full Vitest suite (unit tests for domain logic, API integration tests, UI component tests, smoke tests).

---

## 🌐 API Endpoints

All routes return `application/json`. Errors always use the envelope:

```jsonc
{ "error": { "code": "RULE_CODE", "message": "Human-readable text", "fields": [ /* optional */ ] } }
```

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/catalog` | Live item list with remaining stock and sold-out flags |
| `POST` | `/api/quote` | Returns a priced `Quote` without creating a booking |
| `POST` | `/api/bookings` | Validates, prices, checks stock, simulates payment, persists booking |

### `POST /api/bookings` request body

```jsonc
{
  "booking": {
    "booker": { "name": "...", "email": "...", "phone": "...", "age": 35, "attending": true },
    "attendees": [ { "id": "...", "name": "...", "age": 10, "ticket": { "kind": "day", "days": ["2026-11-10"] }, "dinnerDays": [], "garbaDays": [] } ],
    "familyPasses": [],
    "dandiyaQty": 2,
    "promoCode": "SEVA10"   // optional
  },
  "payment": { "cardNumber": "4242424242424242" }  // optional for free bookings
}
```

**Idempotency:** Send an `Idempotency-Key` header. Repeating the same key + identical body replays the original response safely.

---

## 💳 Test Cards (simulated payment)

| Card number | Result |
|---|---|
| `4242 4242 4242 4242` | ✅ Approved |
| `4000 0000 0000 0002` | ❌ Declined |
| Any other number | ❌ Invalid |

---

## 🏷️ Promo Codes

| Code | Type | Effect |
|---|---|---|
| `SEVA10` | Percent | 10% off subtotal |
| `FLAT20` | Flat | \$20 off |
| `KIDSFREE` | Kids-free | Children's entry at no cost |
| `EXPIRED5` | Percent | Expired — rejected at checkout |
| `MAXEDOUT` | Percent | Usage limit reached — rejected at checkout |

---

## 🗄️ Database Schema (D1 / SQLite)

### `inventory`

Tracks remaining stock per item. A `CHECK (remaining >= 0)` constraint makes an oversell fail the entire booking transaction atomically.

### `promo_codes`

Stores promo definitions (kind, value, expiry, max uses). A `CHECK` ensures `uses ≤ max_uses`.

### `bookings`

Persists confirmed bookings. Card data is **never stored** — only the booking, the server-computed quote, and a hash of the original request (for idempotency detection).

---

## 🔒 Business Rules

Key eligibility decisions enforced on the server (`src/domain/eligibility.ts`):

- **D2** — Family Pass: ≤ 2 adults (12+) and ≤ 2 children (5–11), minimum 1 adult; toddlers ride free
- **D5/D6** — Dinner / Garba only on days the attendee has entry
- **D8** — Any group with a child under 12 must include an adult aged 18+
- **D9** — Ages are measured on the first festival day (10 Nov 2026)
- **D12** — Day Pass stock is consumed as `person × day` units

---

## 📦 Deployment

The app is deployed as a **Cloudflare Worker** using Void's built-in deploy tooling:

```bash
# Deploy via Void CLI (wraps wrangler)
pnpm void deploy
```

The `wrangler.json` and binding configuration live in `.void/`. D1 read replication is **disabled** (`readReplication: false`) so inventory reads are always fresh.

**Live URL:** https://sharad-utsav-booking.da11-ae7.workers.dev/

---

## 📝 License

Private — not for redistribution.
