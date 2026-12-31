# Inventory System · Purchases, sales and stock ledger

[Español](README.md) · [CI](https://github.com/HeberYesid/inventory-system/actions/workflows/ci.yml) · [MIT license](LICENSE)

A full-stack application that tracks stock by weight. When a sale is recorded, the API deducts the weight sold and stores the new balance in the product's stock ledger, called *kárdex* in the interface.

## Visual demo

The recording shows the React interface with synthetic data served by a mocked API. It opens the stock dashboard and filters the ledger to show one product's incoming stock, outgoing stock and balance.

![Stock dashboard with synthetic data](docs/demo/dashboard.png)

[Watch the short video (WebM)](https://raw.githubusercontent.com/HeberYesid/inventory-system/main/docs/demo/walkthrough.webm) · [View the stock ledger screenshot](docs/demo/kardex.png)

## Architecture

- [React and TypeScript interface](frontend/src/pages/SalesPage.tsx) for recording purchases and sales and checking stock.
- [NestJS REST API](backend/src/sales/sales.controller.ts) with JWT authentication and role checks for catalog changes.
- [Prisma and PostgreSQL 15](backend/prisma/schema.prisma). The [sale transaction](backend/src/sales/sales.service.ts) saves the order, deducts stock and writes the ledger entry together. The [ledger endpoint](backend/src/kardex/kardex.controller.ts) supports product and date filters.

## Local demo with sample data

Use Node.js 24.15 or a later 24.x release, npm and Docker Compose for PostgreSQL. Run from the repository root in Bash.

```bash
docker compose up -d --wait postgres
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
cd backend
npm ci
npm run prisma:generate
npx prisma migrate deploy
npx prisma db seed
npm run start:dev
```

In PowerShell, use `Copy-Item` for the copy commands. Seed a fresh demo database once. The seed creates demo users and an initial purchase.

Open a second terminal at the repository root.

```bash
cd frontend
npm ci
npm run dev
```

1. Check the [API health endpoint](http://localhost:3000/api/health). Open the [app](http://localhost:5173), sign in with `admin` / `admin123` and solve the addition prompt.
2. In **Productos**, confirm that **Arroz Blanco Premium** has **100 kg** after seeding.
3. In **Ventas**, record a sale of **2.5 kg** at **COP 3,000 per kg**. The expected total is **COP 7,500**.
4. In **Kardex**, select the product and look for a **2.5 kg** outbound entry with a balance of **97.5 kg** and a `SALE-…` reference.

## Tests and CI

| Directory | Commands |
| --- | --- |
| `frontend/` | `npm test -- --run` and `npm run build` |
| `backend/` | `npm run prisma:generate`, `npm test -- --runInBand` and `npm run build` |
| `backend/` with a migrated and seeded test database | `npm run test:e2e -- --runInBand` |

[GitHub Actions](.github/workflows/ci.yml) runs tests, builds both apps and builds their Docker images on PRs and pushes to `main`. The backend runs its E2E tests against a temporary PostgreSQL instance. The [E2E suite](backend/test/app.e2e-spec.ts) checks sales and purchases and writes their test stock movements.

## Current scope

The demo runs locally. The seeded credentials are for that demo, and the sign-in arithmetic prompt is checked in the browser. The sale walkthrough assumes sequential use. The stock check runs before the write transaction, so simultaneous sales need additional validation.

[Project docs](docs/README.md) · [API reference](docs/API_DOCUMENTATION.md) · [Database schema](backend/prisma/schema.prisma)
