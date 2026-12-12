# GArepas Management

I built GArepas Management, the operations console for GArepas, a family arepa business in Cartagena, Colombia. It covers sales and cash, inventory, production, expenses and reports, and it also serves the public digital menu.

The app is a rewrite of a Spring Boot and Thymeleaf version that now lives in a private repository, with the same tables and business rules.

Stack: Next.js 16 (App Router), TypeScript, Drizzle ORM, PostgreSQL and Tailwind CSS. The deploy target is Railway.

## How a sale is registered

The core is `registrarVenta` in `src/app/actions/ventas.ts`, and a whole sale runs in one database transaction.

```mermaid
flowchart TD
    A["POS submits the order"] --> B["Validate lines, payment method, customer and channel"]
    B --> C{"Open shift?"}
    C -- no --> X["Error: open the day before charging"]
    C -- yes --> D["Merge repeated products"]
    D --> E["Lock product rows in id order (SELECT ... FOR UPDATE)"]
    E --> F{"Enough stock?"}
    F -- no --> Y["Roll back with a clear message"]
    F -- yes --> G["Price lines and extras from the database, add tax"]
    G --> H["Insert sale, lines and extras"]
    H --> I["Decrement stock"]
    I --> J["Commit, refresh pages, redirect to the receipt"]
```

- I lock the product rows in id order so two registers charging at once cannot deadlock.
- Prices come from the database, never from the client.
- Made-to-order products and products without stock control skip the stock check.
- A credit sale needs a customer and a due date. A cash sale computes the change.

## What it does

- The POS calculates change, accepts stackable bills, takes a note per item and priced extras, and tags each sale with a channel (counter, WhatsApp, app, event or retail) that can carry a commission.
- A shift opens with a starting float and closes with a cash count. The app stores the difference between expected and counted cash and shows it in reports.
- Pages update without reloading. Postgres `NOTIFY` triggers feed a Server-Sent Events stream (`/api/eventos`) that calls `router.refresh()`, so a sale on another device shows up within seconds.
- Inventory, recipes and production store every quantity in a base unit (g, ml, unit). `src/lib/units.ts` is the only place with conversion factors, and costs and margins come from the recipes.
- `/analisis` shows sales with a moving average, income against expenses, an hour-by-day heat map, margin and food cost per product, net per channel and receivables by age. It also computes recommendations and shows the threshold that triggers each one.
- The public menu lives at `/menu`, with its JSON API at `/api/public/menu`.
- The cashier role reaches the POS, customers, payments and receipts. The catalog, reports, users and settings belong to the owner role.
- An interactive tutorial walks through the real screens, so the client does not need a call to learn the app.

## Decisions

- I wrote my own auth with `jose` instead of using Auth.js. There are two roles and one credentials form, and `bcryptjs` checks the existing hashes (JWT HS256 in an httpOnly cookie).
- Money is `numeric`, rounded with `round2()` on write, like the `BigDecimal` of the old backend. If billing ever scales, I would move to cents.
- Every quantity uses base units, and conversion happens only at the edges.
- Dates are stored in UTC because Railway runs in UTC, and shown in Bogotá time.

## Run it locally

```bash
cp .env.example .env.local        # set DATABASE_URL and AUTH_SECRET
npm ci
npm run db:migrate                # apply Drizzle migrations
npm run db:seed                   # development only: users and a sample menu
npm run dev                       # http://localhost:3000
```

Public routes: `/login`, `/menu`, `/api/public/menu`. Everything else needs a session, and `/usuarios` and `/configuracion` need the owner role.

## Deploy on Railway

The app is built to run on the same Postgres database the previous system used. The migrator recognizes a database created by Flyway and applies only the new changes.

1. Set `DATABASE_URL` (reference the Railway Postgres) and `AUTH_SECRET` (`openssl rand -base64 48`).
2. Deploy from the `v3` branch (a `Dockerfile` is included). The container runs the migrations and then starts the server.
3. Classify existing products for the public menu (safe to repeat): `npm run db:clasificar-carta`.
4. If you need a new admin: `ADMIN_USERNAME=admin ADMIN_PASSWORD='...' npm run db:admin`.

`railway.json` declares the healthcheck at `/api/health` (it checks the database). Applied migrations are recorded in `_migraciones`.

## Scripts

| Script | What it does |
|---|---|
| `npm run dev` / `build` / `start` | Next.js cycle |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run test:units` | self-checks for units, costs, production, expenses, analytics and alert rules |
| `npm run db:generate` | generate SQL from `src/db/schema.ts` |
| `npm run db:migrate` / `db:migrate:prod` | apply migrations / migrate the production database |
| `npm run db:admin` | create or update an admin user from environment variables |
| `npm run db:clasificar-carta` | assign section and description to existing products |
| `npm run db:seed`, `db:carta-real`, `db:demo` | development only: sample data |

## Project layout

```
src/
├── app/
│   ├── (consola)/         private shell: navigation and modules
│   ├── login/             session (JWT in an httpOnly cookie)
│   ├── menu/              public menu
│   ├── api/               health, live events, public menu JSON
│   └── actions/           server actions per domain
├── components/            UI per domain
├── db/                    Drizzle schema, migrations, dev seeds
└── lib/                   session, auth, money, units, validators
```

## What is missing

- There is no PWA yet (manifest and service worker).
- I enforce "one open shift at a time" in code, not with a partial unique index in the database.
- Regression coverage is five self-check files, not a full suite.
