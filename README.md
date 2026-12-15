# DEMO — Flagship E-Commerce Platform for India

**The Curated Destination for All Things Quality**

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/roventis/demo-ecommerce-store)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react)](https://react.dev)
[![Vite 8](https://img.shields.io/badge/Vite-8-646CFF?logo=vite)](https://vite.dev)
[![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss)](https://tailwindcss.com)
[![Node 24](https://img.shields.io/badge/Node-24-339933?logo=node.js)](https://nodejs.org)
[![Express 5](https://img.shields.io/badge/Express-5-000000?logo=express)](https://expressjs.com)
[![SQLite WAL](https://img.shields.io/badge/SQLite-WAL-003B57?logo=sqlite)](https://www.sqlite.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[![CI](https://github.com/roventis/demo-ecommerce-store/actions/workflows/ci.yml/badge.svg)](https://github.com/roventis/demo-ecommerce-store/actions/workflows/ci.yml)

DEMO is a complete, full-stack B2C e-commerce platform built specifically for
the Indian market: an editorial, luxury-styled React 19 / Tailwind CSS v4
storefront, an Express 5 API on Node's native SQLite (`node:sqlite`) running
WAL mode, INR pricing in integer paise, 18% GST, and one-click deployment to
Render via Blueprint.

> **Demo project.** This repository is a working demonstration store with
> seeded demo data and public demo logins (see
> [Demo logins](#demo-logins)). Payments are **simulated only** — Razorpay
> runs in test/simulated mode and no real money moves. Do not use it with
> real customer data or real payment credentials without hardening it first
> (see [Limitations](#limitations)).

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Local setup](#local-setup)
- [Testing](#testing)
- [Deployment (Render)](#deployment-render)
- [Project structure](#project-structure)
- [Environment variables](#environment-variables)
- [Demo logins](#demo-logins)
- [Limitations](#limitations)
- [License](#license)

## Features

### Storefront

- **Catalog with search and category filters** — browse products, filter by
  category, search by name.
- **Product detail pages** — images, highlights, specifications, MRP
  strike-through pricing, star ratings and review counts.
- **Slide-over cart drawer** — opens as soon as an item is added; quantity
  controls and remove.
- **Wishlist** — save products for later (signed-in customers).
- **4-step express checkout** — validates Indian mobile numbers (+91) and
  6-digit PIN codes before the order is placed.
- **Guest checkout** — buy without an account; the guest cart (tracked by a
  session id) merges into the customer account on sign-in.
- **Customer accounts** — register / sign in, view order history.
- **Informational pages** — About, Contact, FAQ, Shipping, Returns, Privacy
  and Terms pages are part of the single-page app.

### Indian market behaviour

- **INR pricing in integer paise** — all money (`price_paise`,
  `total_paise`, `discount_paise`, `tax_paise`) is stored as integers; no
  floating-point money anywhere.
- **18% GST** — tax is calculated server-side on every quote and order.
- **PIN-code delivery rules** — 6-digit PIN validation with per-PIN
  delivery estimates and Cash on Delivery availability (e.g. `560038`
  Bengaluru, COD available; `190001` Srinagar, no COD).
- **Coupons** — percentage coupons validated server-side (e.g. `DEMO10`).
- **Shipping rules** — free delivery above ₹999, ₹99 standard fee, +₹49 COD
  fee, all calculated server-side.

### Checkout and payments

- **Server-side pricing** — the client never sets prices. `/api/checkout/quote`
  recalculates subtotal, discounts, tax and shipping from database rules.
- **Atomic, idempotent order creation** — orders are created inside an
  explicit SQLite transaction that validates stock per item, decrements
  inventory and records inventory movements; a repeated submission does not
  create a duplicate order.
- **Razorpay (simulated)** — test-mode / simulated Razorpay flow with
  server-side signature verification for demo orders. No real gateway, no
  real card data.
- **Cash on Delivery (COD)** — where the destination PIN allows it.

### Admin console (Operations Hub)

- **Live GMV metrics and order pipeline** — order status transitions from
  the admin dashboard.
- **Catalog management** — products, categories, stock adjustments.
- **Role-based access control** — `SUPER_ADMIN`, `STORE_ADMIN`,
  `PRODUCT_MANAGER`, `ORDER_MANAGER`, `CUSTOMER_SUPPORT`, `CUSTOMER`.
  Admin routes enforce roles with JWT middleware.
- **Audit logging** — critical admin actions are written to `audit_logs`
  with user, action, entity and IP address.

### Security (built in)

- JWT authentication (Bearer tokens) with bcrypt password hashing.
- Security headers (`X-Frame-Options`, `X-Content-Type-Options`,
  `Referrer-Policy`).
- In-memory rate limiting on auth and checkout endpoints
  (50 requests / 60 seconds per IP + path).
- Parameterised queries only (`node:sqlite` prepared statements).
- See [`SECURITY.md`](SECURITY.md) for the full picture and the known
  demo-only limitations.

## Screenshots

All screenshots are real captures of the running store, generated by
`tests/e2e_runner.js` (Playwright).

| | |
|---|---|
| ![Storefront home](docs/screenshots/01_storefront_home.png) | ![Catalog with filters](docs/screenshots/02_catalog_filtered.png) |
| *Storefront home* | *Catalog with filters* |
| ![Product details](docs/screenshots/03_product_details.png) | ![Cart drawer](docs/screenshots/04_cart_drawer.png) |
| *Product details* | *Cart drawer* |
| ![Checkout](docs/screenshots/05_checkout_screen.png) | ![Order confirmation](docs/screenshots/06_order_confirmation.png) |
| *Checkout* | *Order confirmation* |
| ![Admin dashboard](docs/screenshots/07_admin_dashboard.png) | ![Admin products](docs/screenshots/08_admin_products.png) |
| *Admin dashboard* | *Admin products* |
| ![Mobile storefront](docs/screenshots/09_mobile_storefront.png) | ![Mobile catalog](docs/screenshots/10_mobile_catalog.png) |
| *Mobile storefront* | *Mobile catalog* |

## Architecture

One Express 5 application serves both the REST API and the pre-built React
SPA (with client-side routing fallback) on a single port. The database is a
single SQLite file accessed through Node's native `node:sqlite` binding —
no native build tools, no database server.

```text
  React 19 SPA (client/) ── REST/JSON ──> Express 5 (server/index.js)
     Tailwind v4, Lucide icons              ├─ JWT auth + RBAC middleware
     Vite dev server :5174                  ├─ rate limiting, audit logging
     (proxies /api to :3000)                ├─ server-side pricing / GST engine
                                            ├─ atomic order transactions
                                            └─ static serving of client/dist
                                                        │
                                                        ▼
                                           SQLite, WAL mode (database/)
                                              24 normalized tables
                                              foreign_keys = ON
                                              money in integer paise
```

- **Client (`client/`)** — single-bundle React 19 app (`src/App.jsx`,
  ~3,400 lines) with page state instead of a router; Tailwind CSS v4
  CSS-first `@theme` configuration; Lucide icons.
- **Server (`server/index.js`)** — Express 5, JWT authentication,
  role middleware, rate limiter, request/audit logging, health endpoint
  (`/api/health`), checkout quote (`/api/checkout/quote`), order creation
  (`/api/orders/create`), PIN check
  (`/api/shipping/check-pincode/:pincode`).
- **Database (`database/`)** — `db.js` (connection), `schema.sql`
  (24 normalized tables: users, categories, products, product_images,
  product_variants, reviews, inventory_logs, orders, order_items,
  payments, refunds, addresses, wishlists, carts, cart_items, coupons,
  pincode_rules, audit_logs, …), `seed.js`, and the seeded `demo.db`.
- Full design detail: [`docs/PROJECT_ARCHITECTURE.md`](docs/PROJECT_ARCHITECTURE.md),
  [`docs/API_DOCUMENTATION.md`](docs/API_DOCUMENTATION.md),
  [`docs/DATABASE_SCHEMA.md`](docs/DATABASE_SCHEMA.md).

## Tech stack

| Layer | Choice | Version |
|---|---|---|
| Storefront | React + Vite + Tailwind CSS | React 19.3, Vite 8.3, Tailwind v4.3 |
| API | Express | 5.3 |
| Runtime | Node.js (`node:sqlite`, native) | ≥ 22.5 (tested on 24.21.0) |
| Database | SQLite, WAL mode | native, no native add-ons |
| Auth | JSON Web Tokens + bcryptjs | JWT 9, bcryptjs 3 |
| Tests | Vitest | 5.1 |
| Deploy | Render Blueprint | `render.yaml` |
| Icons | Lucide React | 1.77 |

## Local setup

Prerequisites: **Node.js 22+** (tested on Node.js v24.21.0) and npm.

```bash
git clone https://github.com/roventis/demo-ecommerce-store.git
cd demo-ecommerce-store
npm install
npm start
```

The server starts on **`http://localhost:3000`** and serves both the API and
the pre-built, production-optimized React storefront (`client/dist/` is
committed, so no build step is needed to run it). On Windows, double-click
`start.bat` instead — it checks Node, seeds the database if missing, and
launches the server.

Seed the database manually (only needed if the database file is missing —
`start.bat` does this automatically):

```bash
npm run seed
```

### Development mode (hot reload)

```bash
npm run server   # API on http://localhost:3000
npm run client   # Vite dev server on http://localhost:5174, /api proxied to :3000
```

### Other scripts

| Command | What it does |
|---|---|
| `npm start` / `npm run server` | Run the Express server (`server/index.js`) |
| `npm run client` | Vite dev server for the storefront (`vite client --port 5174`) |
| `npm run build` | Production build of the storefront (`vite build client` → `client/dist`) |
| `npm run render-build` | Render build step (`npm install --include=dev && npm run build`) |
| `npm run seed` | Initialise / re-seed the database (`database/seed.js`) |
| `npm test` | Run the Vitest suite |
| `npm run test:watch` | Vitest in watch mode |

## Testing

```bash
npm test          # vitest run tests --root .
npm run test:watch
```

The suite (`tests/api.test.js`, 6 tests) covers the backend engine and
database rules:

1. Product catalog queries, search, and category counts.
2. 6-digit Indian PIN-code delivery rules (Bengaluru COD available,
   Srinagar COD unavailable).
3. Coupon discount calculation in paise (`DEMO10` on ₹10,000.00 → ₹1,000.00 off).
4. Overselling prevention when stock is zero or insufficient.
5. Order creation atomicity and transaction rollback safety (test order is
   created and cleaned up; stock is restored).
6. RBAC permissions for administrative routes.

Tests run against the seeded demo database (`database/demo.db`).

`tests/e2e_runner.js` is a separate, **manual** Playwright script that drives
the running store in a real browser and regenerates the screenshots in
`docs/screenshots/`. It is **not** part of `npm test` and Playwright is not
a project dependency — install it separately and have the server running on
`:3000` before using it.

## Deployment (Render)

One-click deploy with the Render Blueprint:

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/roventis/demo-ecommerce-store)

1. Click **Deploy to Render** above (or open
   <https://render.com/deploy?repo=https://github.com/roventis/demo-ecommerce-store>).
2. Log into Render and click **Apply**.
3. Render provisions the web service with SSL automatically.

The Blueprint (`render.yaml`) defines a single free-plan web service
(`demo-ecommerce-platform`, region Oregon):

- **Build command:** `npm run render-build`
- **Start command:** `npm start`
- **Node version on Render:** `22.14.0` (pinned in the Blueprint; local
  development was tested on Node 24.21.0).
- **Environment:** `NODE_ENV=production`, `CURRENCY=INR`,
  `TIMEZONE=Asia/Kolkata`, `GST_RATE=0.18`; `JWT_SECRET` is generated by
  Render at deploy time. Razorpay keys in the Blueprint are test/demo
  values.

On the free plan the service may take a moment to wake up after idle
periods. Full guide: [`docs/RENDER_DEPLOYMENT.md`](docs/RENDER_DEPLOYMENT.md)
and [`docs/DEPLOYMENT_GUIDE.md`](docs/DEPLOYMENT_GUIDE.md).

## Project structure

```text
.
├── client/                 React 19 SPA (src/App.jsx, src/main.jsx, src/index.css)
│   └── dist/               Pre-built storefront served by the server (committed)
├── server/
│   └── index.js            Express 5 API + static SPA serving (single entrypoint)
├── database/
│   ├── db.js               SQLite connection (WAL, foreign keys on)
│   ├── schema.sql          24 normalized tables
│   ├── seed.js             Seed data (products, users, coupons, PIN rules)
│   └── demo.db             Seeded demo database
├── tests/
│   ├── api.test.js         Vitest suite (6 tests) — run by `npm test`
│   └── e2e_runner.js       Manual Playwright screenshot runner
├── docs/                   Architecture, API, schema, deployment, design system
│   └── screenshots/        10 real store captures (see gallery above)
├── vite.config.js          Vite root: client/, dev port 5174, /api proxy, outDir client/dist
├── render.yaml             Render Blueprint (free plan, Node 22.14.0)
├── package.json            Single package: scripts, dependencies, engines (node >= 22.5)
├── .env.example            Environment template (demo/test values only)
└── start.bat               Windows one-click launcher
```

## Environment variables

Copy `.env.example` to `.env` and set real values. Never commit `.env`
(it is gitignored).

| Variable | Example | Notes |
|---|---|---|
| `PORT` | `3000` | Server port |
| `NODE_ENV` | `production` | |
| `JWT_SECRET` | *(set your own)* | **Required in production** — the code falls back to a demo secret if unset (see `SECURITY.md`) |
| `DATABASE_PATH` | `./database/demo.sqlite` | SQLite file path |
| `RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET` | `rzp_test_…` | Test/demo values only — payments are simulated |
| `CURRENCY` | `INR` | |
| `TIMEZONE` | `Asia/Kolkata` | |
| `GST_RATE` | `0.18` | 18% GST |

## Demo logins

These are **public demo accounts** for trying the store. Change or
re-seed them before any real use.

| Role | Email | Password |
|---|---|---|
| Super Admin | `admin@demo.com` | `Admin@123456` |
| Customer | `priya@example.com` | `Customer@123` |

## Limitations

Honest limits of this demo — not bugs, but things to know before relying
on it:

- **Payments are simulated.** Razorpay runs in test/simulated mode; no
  real gateway, no real card data, no real money moves.
- **Demo secrets in source.** The server falls back to a hard-coded demo
  `JWT_SECRET` when the environment variable is unset, and the demo
  admin/customer passwords are public by design. Set `JWT_SECRET` and
  re-seed credentials before any real deployment.
- **Single-file SQLite.** One database file, one instance — no
  replication, no multi-instance scaling.
- **No automated e2e in CI.** The Playwright screenshot runner is manual;
  CI runs the Vitest API suite and the production build only.
- **Free Render plan.** The Blueprint uses Render's free plan; the service
  may sleep when idle and take a moment to wake.

## License

MIT — see [`LICENSE`](LICENSE). Copyright (c) 2026 Roventis Technologies.

## Built By

Built by [Roventis Technologies](https://roventis.dpdns.org) — web, mobile, and custom software for modern businesses, based in Mandya, Karnataka, India.


## Support

For help or questions about this demo, see [SUPPORT.md](SUPPORT.md) or email roventistechnologies@gmail.com. Security issues should be reported as described in [SECURITY.md](SECURITY.md).



## Related Projects

- [ROVENTIS RETAIL](https://github.com/roventis/roventis-retail) — offline-first desktop POS and retail management
- [Roventis Technologies website](https://github.com/roventis/roventis-technologies) — official company site
- [Misty Valley Resort](https://github.com/roventis/misty-valley-resort) — resort and events website
