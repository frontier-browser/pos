# Retail Counter POS

A browser-based retail point-of-sale portal built with Next.js 16 App Router, React 19, TypeScript, Tailwind CSS 4, Prisma 7, and PostgreSQL. It includes a barcode-first checkout register, staff PIN sign-in, inventory and variant management, composite bundles, purchase-order receiving, customer records, returns, till operations, reporting, and browser-generated A4 PDF invoices.

## Requirements

- Node.js 20.19 or newer (Node 22 LTS recommended; Next.js 16 requires Node.js 20.9 or newer)
- npm 10 or newer
- Docker Desktop / Docker Engine for the included PostgreSQL service, or your own PostgreSQL 15+ database
- A modern desktop browser (Chrome or Edge recommended)

## Run locally

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create your local environment file:

   ```bash
   cp .env.example .env
   ```

   On Windows PowerShell use `Copy-Item .env.example .env`.

3. Generate a strong session secret. For example:

   ```bash
   openssl rand -base64 32
   ```

   Put the generated value in `SESSION_SECRET` in `.env`. Never use the example secret for a deployed store.

4. Start PostgreSQL with Docker:

   ```bash
   docker compose up -d db
   ```

   If you already have PostgreSQL, update `DATABASE_URL` in `.env` instead.

5. Generate the Prisma client, create the development schema, and seed sample data:

   ```bash
   npm run db:generate
   npm run db:migrate -- --name init
   npm run db:seed
   ```

6. Start the web server:

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000).

To create a production build after configuring the database and environment:

```bash
npm run build
npm run start
```

## Demo staff PINs

| Role | Email | PIN |
|---|---|---|
| Manager | `manager@example.com` | `1234` |
| Cashier | `cashier@example.com` | `0000` |

The seeded accounts are development fixtures. Change both PINs immediately and create individual staff accounts before using this system with real sales. The app hashes PINs with bcrypt; the plain-text PINs are only present in this documentation and the seed source so a local developer can sign in.

The seed also creates sample retail products, apparel variants, two customer records, a supplier, and gift card code `GIFT-DEMO-100` with a BDT 1,000 test balance.

## Main routes

- `/register` — barcode-first counter register, fixed/percentage line and cart discounts, parked carts, checkout and A4 invoice generation
- `/orders` — invoice search, PDF reprint, partial/full returns, stock disposition, voids
- `/inventory` — products, variants, bundles, adjustments, purchase orders, receiving, barcode label sheets
- `/customers` — customer lookup and CRM records
- `/reports` — manager-only sales, tax, margin, cashier and stock analytics
- `/settings` — store details, tax and invoice settings, staff PINs, gift cards, time clock, till and Z-report

## A4 invoices

The browser generates vector-based A4 PDFs using jsPDF and jspdf-autotable. Invoices include store/tax identity fields, invoice and cashier metadata, customer information, item lines including variant and serial/IMEI values, discount and tax summaries, payment allocations, cash change, return policy, and an invoice barcode. Gift receipts hide all item prices and totals while retaining product identifiers for returns. The PDF is downloaded by the browser and can be printed using the browser's normal PDF viewer/print interface.

Enter the store's actual legal name, address, VAT/GST and TIN values in Settings before issuing invoices. Tax rates are decimal fractions: `0.05` means 5%. The seed uses a zero tax rate and clearly marked demo registration values; configure the real jurisdiction-specific tax rules before going live.

## Offline behavior

The register stores its last loaded catalogue/customer/store data in localStorage and cash-only offline sale payloads in IndexedDB (with a localStorage queue mirror). The service worker caches the register shell and last staff identity response for offline boot. It only queues offline cash checkout when this browser has verified an open till session within the previous 12 hours while online; each cash tender is linked to that exact till session, and a queued sale will not silently post into a later shift. The checkout request carries a browser-generated idempotency key and invoice number so a retry after a lost response does not create a second sale. The queue is retained locally and the app attempts to submit queued sales when connectivity returns; pending records are retried from the browser that created them. Manager PINs are deliberately not written into the offline queue. A queued sale requiring a greater-than-15% discount override must be synced while a manager is signed in. The service worker caches the offline shell and static app assets.

This is browser-level resilience, not a distributed offline-first database: open the register and load the current catalog while connected before relying on a network outage. Catalog edits, inventory receiving, staff changes, reporting, and returns still require a server connection. Cash checkout requires an open till session; keep that session open through a network outage and sync its queued sales before closing the till. Offline card, mobile-wallet, gift-card, and store-credit tenders are blocked because balances and external authorisations cannot be confirmed without the server. Offline receipts are explicitly marked **PENDING SYNC**. Offline checkout should be enabled only after testing the shop's exact browser/device workflow and reconciliation requirements.

## Integrations and production boundaries

- **Cash drawer hardware:** drawer float, movements and Z-report are recorded in PostgreSQL; a physical drawer kick cable/network relay is not driven by this build.
- **Card/NFC terminal:** this build records card/NFC tender amount and optional last four digits/reference. It does not claim to authorize, capture, void, or refund a card. Connect a payment processor/terminal SDK and verify payment status server-to-server before treating card transactions as settled.
- **Mobile wallet / bank transfer:** references are logged; external payment verification is not implemented.
- **Multi-device synchronization:** connected devices share PostgreSQL-backed data. An offline queue belongs to its originating browser and syncs on reconnection; conflict resolution for concurrent offline edits is not implemented.
- **Fiscal compliance:** the PDF is a configurable tax-invoice template, not a certified fiscal device or jurisdiction-specific tax integration. Validate required invoice numbering, VAT/tax wording, retention, and reporting rules with a qualified local accountant or tax professional before issuing statutory invoices.
- **Operations/security:** deploy behind HTTPS, use a managed PostgreSQL service with backups and least-privilege credentials, set strong unique staff PINs, rotate `SESSION_SECRET`, configure rate limiting and monitoring at the hosting layer, and test restore/reconciliation procedures. The seeded PINs and sample tax data are for development only.

## Useful commands

```bash
npm run lint           # TypeScript type-check
npm run db:generate    # Regenerate Prisma client
npm run db:migrate     # Create/apply a local development migration
npm run db:deploy      # Apply committed migrations in production
npm run db:seed        # Load sample store, staff and catalog data
npm run db:studio      # Open Prisma Studio
npm run db:test        # Verify database connectivity and seeded records
```

## Project structure

```text
prisma/                 Prisma schema and seed script
scripts/                Database smoke test
public/                 Offline shell and service worker
src/app/api/            Next.js route handlers
src/app/                Register and back-office pages
src/components/         Shared navigation and session shell
src/lib/                Prisma, auth, offline queue, invoice/PDF helpers
```
