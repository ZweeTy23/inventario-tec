# Inventario Tec

Inventory management system for a warehouse: stock, movements, approvals, reports and audit log. Team project with a React client and a Node.js API.

## Features

- Role-based access for three profiles: **Warehouse clerk** (entries, exits, transfers), **Manager** (approvals, metrics, valuation) and **Administrator** (users, roles, permissions, audit log)
- Products, categories, suppliers and locations
- Stock levels per location
- Movements: purchase entry, return entry, sale exit, loss exit, expired exit and transfer, with a pending / approved / rejected workflow
- Cost history for valuation (Kardex)
- Reports with PDF and Excel export
- In-app notifications
- Audit log of user actions
- Interactive API docs (Swagger / OpenAPI 3.0)

## Stack

| Part | Technology |
|---|---|
| API (`server/`) | Node.js, Express, TypeScript, Prisma ORM, PostgreSQL, Zod validation, JWT |
| Client (`client/`) | React, Vite, Tailwind CSS, Flowbite, jsPDF, SheetJS |
| Database | PostgreSQL through Docker Compose |

## Run locally

1. Start the database:

```bash
docker-compose up -d
```

2. Start the API:

```bash
cd server
cp .env.example .env
npm install
npm run db:setup
npm run dev
```

The API runs at `http://localhost:3000/api`. Swagger UI is at `http://localhost:3000/api/docs`.

3. Start the client:

```bash
cd client
cp .env.example .env
npm install
npm run dev
```

The client runs at `http://localhost:5173`.

The seed creates a development admin account (`admin@inventario.com` / `admin123`). Change it before any real use.

## API basics

- Send `Authorization: Bearer <token>` on protected routes. Get the token from `POST /api/auth/login`.
- Status codes: `200`, `201`, `400` (validation), `401`, `403` (missing permission), `404`, `500`.
- Movements endpoint details: [MOVEMENTS_API.md](MOVEMENTS_API.md).

## Structure

```
client/   React app (pages, components, hooks, API client)
server/   Express API (modules, controllers, middlewares, Prisma schema and seed)
```