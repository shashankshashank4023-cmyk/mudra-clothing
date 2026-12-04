# 🏛️ MUDRA Atelier — Haute Sartorial Menswear Platform

[![CI](https://github.com/shashankshashank4023-cmyk/mudra-clothing/actions/workflows/ci.yml/badge.svg)](https://github.com/shashankshashank4023-cmyk/mudra-clothing/actions/workflows/ci.yml)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?style=flat&logo=vercel&logoColor=white)](https://mudra-clothing.vercel.app/)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-5.3-000000?style=flat&logo=express&logoColor=white)](https://expressjs.com/)
[![Vite](https://img.shields.io/badge/Vite-5.1-646CFF?style=flat&logo=vite&logoColor=white)](https://vitejs.dev/)

A full-stack bespoke luxury menswear e-commerce platform and sartorial concierge system engineered with **React 18**, **Vite**, **Express 5**, and a **dual-runtime portable JSON persistence engine** that runs identically as a standalone Node server (Render) or serverless API (Vercel).

> **Live Storefront:** **[https://mudra-clothing.vercel.app/](https://mudra-clothing.vercel.app/)**

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://dashboard.render.com/blueprints/new?repo=https://github.com/shashankshashank4023-cmyk/mudra-clothing)
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/shashankshashank4023-cmyk/mudra-clothing)

---

## System Architecture

`server/app.js` cleanly separates Express application logic from `server/index.js` (HTTP listener) and `api/index.js` (Vercel serverless export), allowing zero-change deployment across containerized Node hosts and ephemeral serverless runtimes.

```mermaid
flowchart LR
    Client["React 18 SPA<br/>(Vite + ShopContext)"] -->|"/api/*"| Router{"Runtime Target"}
    Router -->|"Vercel (vercel.json)"| Serverless["api/index.js<br/>(Serverless Export)"]
    Router -->|"Render / Local Node"| Server["server/index.js<br/>(Express + Static dist/)"]
    Serverless --> App["server/app.js<br/>(Express 5 REST API)"]
    Server --> App
    App --> Engine["server/db.js<br/>(Catalog, COD Rules, Orders)"]
    Engine -->|"Local / Render"| LocalDB["server/data/database.json"]
    Engine -->|"Serverless Cold Start"| TmpDB["/tmp/database.json<br/>(Seeded from database.json)"]
```

---

## Key Engineering Features

- **Dual-Runtime Persistence & Serverless Bootstrapping**:
  - Detects `VERCEL` / `AWS_LAMBDA_FUNCTION_NAME` at runtime in `server/db.js`, automatically seeding writable `/tmp/database.json` from the bundled catalog (`server/data/database.json`) and `src/data/products.js` with inventory tracking (`stockCount` and SKU `MDR-<ID>`).
- **Rule-Driven Cash on Delivery (COD) Engine**:
  - Real-time validation via `POST /api/payments/cod/validate` enforcing luxury insurance bounds (**₹1,000 – ₹50,000**) and 6-digit Indian postal code validation (`/^[1-9][0-9]{5}$/`).
  - Tiered fulfillment routing distinguishing metro white-glove master-tailor hubs (`White-Glove Master-Tailor COD Concierge`) from `Secured Insured Express COD Courier`.
  - Generates order-level COD verification tokens (`COD-ATELIER-XXXXXX`) and cash settlement vouchers (`RCP-CASH-XXXXX`).
- **Interactive Bespoke Studio & Sartorial Matchmaker**:
  - Real-time monogram customization, thread color, Cupro lining, and collar configuration persisted through `POST /api/bespoke`.
  - Interactive outfit recommendation quiz (`StyleQuizModal.jsx`), paired-garment cross-selling, wishlist drawer, and 3-step checkout flow (`CheckoutModal.jsx`).
- **Atelier Executive Suite (Boutique Admin Portal)**:
  - Protected boutique operations dashboard (`AdminModal.jsx`, default demo passkey: `2026`).
  - Aggregates real-time gross revenue, order volume, subscriber counts, pending bespoke commissions, and one-click COD cash collection settlement (`POST /api/orders/:id/collect-cash`).

---

## REST API Surface (`server/app.js`)

| Domain | Method & Endpoint | Purpose |
| :--- | :--- | :--- |
| **Health** | `GET /api/health` | Service status, version, and ISO timestamp |
| **Catalog** | `GET /api/products` | Filter by `collection`, `category`, `maxPrice`, `search`, and `sort` |
| **Catalog CRUD** | `GET / POST / PUT / DELETE /api/products/:id` | Single-item lookup and inventory administration |
| **Lookbooks** | `GET /api/lookbooks` | Curated editorial ensemble definitions |
| **Payments & COD** | `GET /api/payments/methods` | Available payment rails (`cod`, `upi`, `card`) and caps |
| **COD Validation** | `POST /api/payments/cod/validate` | Order total ceiling & 6-digit pincode tier verification |
| **Orders** | `POST / GET /api/orders`, `PATCH /api/orders/:id/status` | Create orders, decrement stock, and advance fulfillment state |
| **Cash Settlement** | `POST /api/orders/:id/collect-cash` | Mark COD paid, set `Delivered`, and issue `RCP-CASH-*` receipt |
| **Bespoke** | `POST / GET /api/bespoke` | Register and list custom monogramming / atelier commissions |
| **Client Club** | `POST / GET /api/newsletter` | Deduplicated private newsletter subscription storage |
| **Analytics** | `GET /api/admin/analytics`, `GET /api/admin/orders` | Executive revenue, order, and inquiry telemetry |

---

## Project Structure

```text
mudra-clothing/
├── .github/workflows/ci.yml      # Syntax, Vite production build & Express API smoke CI
├── api/index.js                  # Vercel serverless function entrypoint
├── server/
│   ├── app.js                    # Express 5 API router & static SPA fallback
│   ├── db.js                     # Portable JSON DB, COD policy engine & analytics
│   ├── index.js                  # Standalone HTTP server launcher (port 3000)
│   └── data/database.json        # Bundled seed catalog, orders & subscribers
├── src/
│   ├── components/               # Modular UI (BespokeCustomizer, CheckoutModal, AdminModal, etc.)
│   ├── context/ShopContext.jsx   # Global cart, wishlist, toast & catalog filter state
│   ├── data/products.js          # Curated 12-piece menswear catalog & lookbooks
│   └── services/api.js           # Typed fetch wrapper for /api/* endpoints
├── render.yaml                   # Render blueprint (node free tier)
└── vercel.json                   # Vercel SPA + /api/* rewrite configuration
```

---

## Local Development

```bash
# 1. Clone the repository
git clone https://github.com/shashankshashank4023-cmyk/mudra-clothing.git
cd mudra-clothing

# 2. Install dependencies
npm install

# 3. Build frontend production bundle
npm run build

# 4. Start full-stack server (API + built SPA on http://localhost:3000)
npm start
```

For hot-reloading frontend development:

```bash
npm run dev
```

---

## License & Commercial Rights

All commercial and client handover rights belong to the repository owner.
Prepared for sovereign boutique client deployment.
