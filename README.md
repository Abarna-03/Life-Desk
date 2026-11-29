# LifeDesk

> Your home's assets, documents, subscriptions and repairs — all in one place.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-5FA04E?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38BDF8?logo=tailwindcss&logoColor=white)

**LifeDesk** is a full-stack personal asset-management app. Track everything you
own (electronics, appliances, vehicles, furniture), keep their documents and
warranties in one vault, never miss a subscription renewal, log every repair,
and see the true total cost of ownership over time.

It ships as a **single combined app**: an Express API that also serves the built
React frontend from one process, backed by PostgreSQL.

---

## Features

LifeDesk is organized into a few focused modules:

| Module | What it does |
| --- | --- |
| **Assets** | Central registry of everything you own — brand, serial/model number, purchase price, location, status, and warranty expiry. |
| **LifeAdmin (Vault)** | Store documents — invoices, warranty cards, insurance policies, manuals — optionally linked to an asset, with expiry tracking. |
| **SubSave (Renewals)** | Track subscriptions, AMCs, insurance and utilities with billing cycles, auto-renew flags, and renewal reminders. |
| **FixFlow (Repairs)** | Log maintenance and repairs per asset — service type, provider, labor + parts cost, and status. |
| **Smart Timeline** | A per-asset activity log that powers a chronological view and total-cost-of-ownership calculation. |
| **Analytics** | Spending and portfolio insights across your assets. |
| **Notifications** | Upcoming warranty expiries, subscription renewals, and maintenance due dates. |

Also includes JWT authentication (register / login) and optional password-reset
email.

---

## Screenshots

> _Replace these placeholders with real screenshots once you have them._

| Dashboard | Assets |
| --- | --- |
| ![Dashboard](docs/screenshots/dashboard.png) | ![Assets](docs/screenshots/assets.png) |

| Subscriptions | Timeline |
| --- | --- |
| ![Subscriptions](docs/screenshots/subscriptions.png) | ![Timeline](docs/screenshots/timeline.png) |

---

## Tech Stack

**Frontend**
- React 19 + Vite
- Tailwind CSS 4 with Radix UI primitives (shadcn-style components)
- Lucide icons, light/dark theme toggle

**Backend**
- Node.js + Express 4 (ES modules)
- PostgreSQL (`pg`)
- JWT auth (`jsonwebtoken`), password hashing with `bcryptjs`
- Input validation with `zod`, file uploads via `multer`, email via `nodemailer`

**Deployment**
- Render (single web service) + external Neon Postgres — see [`DEPLOY.md`](./DEPLOY.md)

---

## Project Structure

```
.                          # repo root
├── render.yaml            # Render Blueprint (single combined web service)
├── DEPLOY.md              # deployment guide
├── package.json           # root scripts (dev / build / migrate / install:all)
├── client/                # React + Vite frontend
│   └── src/
│       ├── components/     # dashboard, assets, documents, subscriptions,
│       │                   # maintenance, timeline, analytics, auth, layout, ui
│       └── ...
└── server/                # Express API
    └── src/
        ├── server.js          # app entry (API + serves client/dist)
        ├── config/db.js       # Postgres pool (auto SSL in prod)
        ├── db/migrate.js      # idempotent schema migration
        ├── middleware/auth.js # JWT auth
        └── routes/            # auth, assets, documents, subscriptions,
                               # maintenance, timeline, analytics, notifications
```

---

## Getting Started

### Prerequisites
- Node.js 18+
- PostgreSQL (local) or a connection string (e.g. [Neon](https://neon.tech))

### 1. Install dependencies

```bash
npm run install:all     # installs root + server + client deps
```

### 2. Configure environment

```bash
cp server/.env.example server/.env
```

Fill in your local Postgres credentials (or a `DATABASE_URL`) and set a
`JWT_SECRET`. SMTP vars are optional (only needed for password-reset email).

```env
PORT=5000
DB_USER=postgres
DB_HOST=127.0.0.1
DB_NAME=lifedesk_db
DB_PASSWORD=your_local_password
DB_PORT=5432
JWT_SECRET=change_me_to_a_long_random_string
# Production alternative (takes priority, enables SSL):
# DATABASE_URL=postgres://user:password@host:5432/dbname
```

### 3. Create the database schema

```bash
npm run migrate         # idempotent — safe to re-run
```

### 4. Run in development

```bash
npm run dev             # server on :5000, client on :5173 (HMR)
```

Open **http://localhost:5173**, create an account, and start adding assets.

### Production build (run locally)

```bash
npm start               # builds the client, then serves app + API on :5000
```

Then open **http://localhost:5000**.

---

## API Overview

All `/api/*` routes except auth require a `Authorization: Bearer <token>` header.

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/api/health` | Service + module health check |
| `POST` | `/api/auth/register` | Create an account |
| `POST` | `/api/auth/login` | Log in, returns a JWT |
| `POST` | `/api/auth/forgot-password` | Request a reset email |
| `POST` | `/api/auth/reset-password` | Reset password with token |
| `GET/POST/PUT/DELETE` | `/api/assets` `/:id` | Manage assets |
| `GET/POST/PUT/DELETE` | `/api/documents` `/:id` | Manage documents (Vault) |
| `GET/POST/PUT/DELETE` | `/api/subscriptions` `/:id` | Manage subscriptions (SubSave) |
| `GET/POST/PUT/DELETE` | `/api/maintenance` `/:id` | Manage repairs (FixFlow) |
| `GET` | `/api/timeline/:assetId` | Per-asset activity timeline |
| `GET` | `/api/analytics` | Spending / portfolio analytics |
| `GET` | `/api/notifications` | Upcoming reminders |
| `PUT` | `/api/notifications/:id/read` | Mark a notification read |

---

## Data Model

Seven tables, all scoped per user (cascade on user delete):

- **users** — accounts (bcrypt-hashed passwords)
- **assets** — the central entity everything links to
- **documents** — files linked to an asset or standalone, with expiry
- **subscriptions** — recurring costs with renewal dates and reminders
- **maintenance_records** — repairs with a generated `total_cost` column
- **activity_logs** — events powering the Smart Timeline and cost of ownership
- **notifications** — warranty / renewal / maintenance reminders

See [`server/src/db/migrate.js`](./server/src/db/migrate.js) for the full schema.

---

## Deployment

LifeDesk deploys as **one Render web service** (Express serves the built React
app + the `/api` routes) backed by an external **Neon** Postgres database. The
included [`render.yaml`](./render.yaml) Blueprint handles the build, migration,
and start commands — just paste your `DATABASE_URL` at deploy time.

Full step-by-step instructions are in **[DEPLOY.md](./DEPLOY.md)**.

---

## License

Private project. All rights reserved.
