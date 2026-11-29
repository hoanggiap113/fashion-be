# Fashion Store Backend

REST API backend for the Fashion Store project. The repository currently contains a minimal NestJS starter; the domain modules, MongoDB integration, authentication, seed script, and CI pipeline described as planned below still need to be implemented.

The project workspace is organized into `frontend/` (React + Vite storefront), `backend/` (this NestJS API), `docs/` (project notes), and `ui/` (design assets and references).

## Highlights

- NestJS application written in TypeScript.
- MongoDB is the planned database for product catalog and commerce data.
- Feature modules are organized by business domain to keep controllers, services, schemas, and DTOs together.
- Designed to serve the Fashion Store React frontend through a versioned REST API.
- Current starter endpoint: `GET /` returns `Hello World!`.

## Tech Stack

| Area | Technology |
| --- | --- |
| Runtime | Node.js |
| Language | TypeScript |
| API framework | NestJS 11, Express platform |
| Database | MongoDB (planned; not yet connected) |
| MongoDB integration | Mongoose with `@nestjs/mongoose` (recommended; not installed yet) |
| Package manager | pnpm |
| Unit and e2e tests | Jest, Supertest |

## Project Structure

The current source is still the NestJS starter. The structure below is the proposed feature-module layout as the API grows; create modules as their endpoints and requirements are implemented.

```text
backend/
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   ├── common/                    # Shared guards, pipes, filters, decorators
│   ├── config/                    # Environment and app configuration
│   ├── database/                  # Mongo connection and shared DB setup
│   └── modules/
│       ├── auth/                  # Authentication, sessions/tokens, authorization
│       ├── users/                 # Customer and account management
│       ├── products/              # Product catalog, variants, images
│       ├── categories/            # Product categories and navigation
│       ├── cart/                  # Shopping cart
│       ├── orders/                # Checkout and order lifecycle
│       └── health/                # Liveness/readiness endpoints
├── test/                          # End-to-end tests
├── .env.example                   # Example local configuration (to be added)
└── package.json
```

Each domain module should own its controller, service, DTOs, and persistence schema where applicable. Shared code belongs in `common/`; avoid putting domain-specific rules there.

## Getting Started

### Prerequisites

- Node.js (LTS recommended)
- pnpm
- MongoDB Community Server or access to a MongoDB instance (needed when database integration is implemented)

Check versions:

```bash
node --version
pnpm --version
```

### Setup the project

From the `backend/` directory:

```bash
pnpm install
```

### Configure the database

Start a local MongoDB instance if needed. For example, with Docker:

```bash
docker run --name fashion-mongodb -p 27017:27017 -d mongo:8
```

Use the following local environment values as a starting point:

```dotenv
PORT=3000
MONGODB_URI=mongodb://127.0.0.1:27017/fashion_store
```

Save them in `.env` (which is ignored by Git). **Current status:** this starter does not load `.env` or register a Mongoose connection yet. Add `@nestjs/config`, `@nestjs/mongoose`, and `mongoose`, then register `ConfigModule` and `MongooseModule` in the application module before expecting the API to connect to MongoDB.

### Seed sample data

There is currently no seed script or product schema in this repository. Once the products module is added, implement and expose a repeatable command such as `pnpm run seed` to insert sample categories and products into the database. Keep development seed data separate from production data and make the script safe to rerun (for example, by upserting stable sample IDs).

### Run the app

```bash
# Development with watch mode
pnpm run start:dev

# Standard start
pnpm run start

# Production (build first)
pnpm run build
pnpm run start:prod
```

The server listens on port `3000` by default. Set `PORT` to change it. Visit `http://localhost:3000/`; the current starter responds with `Hello World!`.

## Core Endpoints

Only `GET /` is implemented at this stage. The routes below are a suggested API surface for the storefront and are **planned**, not currently available. Keep the API versioned under `/api/v1` when those modules are built.

| Method | Endpoint | Purpose | Status |
| --- | --- | --- | --- |
| GET | `/` | Starter response | Implemented |
| GET | `/api/v1/health` | Liveness/readiness status | Planned |
| GET | `/api/v1/products` | List/filter products; support pagination and category filters | Planned |
| GET | `/api/v1/products/:id` | Product detail and variants | Planned |
| GET | `/api/v1/categories` | List storefront categories | Planned |
| POST | `/api/v1/auth/register` | Create a customer account | Planned |
| POST | `/api/v1/auth/login` | Authenticate a customer | Planned |
| GET | `/api/v1/cart` | Read the current customer's cart | Planned |
| POST | `/api/v1/orders` | Create an order from the customer's cart | Planned |
| GET | `/api/v1/orders/:id` | Read an order owned by the current customer | Planned |

## Security Model

The current starter has no authentication, authorization, rate limiting, or database access controls. Apply these controls as the corresponding features are introduced:

- Hash passwords with a modern password-hashing algorithm; never store plaintext credentials.
- Authenticate protected routes with short-lived access tokens and a deliberate refresh-token strategy.
- Enforce ownership checks for customer carts and orders, and role-based access for administrative operations.
- Validate request DTOs and reject unexpected fields; return safe error messages without stack traces or secrets.
- Keep secrets in environment variables or a secret manager. Do not commit `.env` files or production credentials.
- Use HTTPS in deployed environments, restrict CORS to trusted storefront origins, and rate-limit authentication and other abuse-prone routes.
- Apply least-privilege MongoDB credentials and avoid exposing the database port publicly.

These are implementation recommendations, not protections already present in the starter.

## Build and Test

Available scripts:

```bash
pnpm run build       # Compile the NestJS app into dist/
pnpm run test        # Run unit tests
pnpm run test:e2e    # Run e2e tests
pnpm run test:cov    # Run tests with coverage
pnpm run lint        # Run ESLint (currently configured with --fix)
pnpm run format      # Format src/ and test/ TypeScript files
```

Run the checks before opening a pull request:

```bash
pnpm run build
pnpm run test
pnpm run test:e2e
```

## CI/CD

No CI/CD workflow is currently configured in this backend repository. A future pipeline should install dependencies from `pnpm-lock.yaml`, run lint/build/unit/e2e checks, and deploy only after checks pass on the protected branch. Configure deployment credentials and environment-specific MongoDB URIs in the CI platform's secret store; never place them in workflow files.

## Troubleshooting

### `pnpm` is not recognized

Install or enable pnpm using the Node.js Corepack version available in your environment, then reopen the terminal and check `pnpm --version`.

### Port 3000 is already in use

Set a different port before starting the server:

```bash
# PowerShell
$env:PORT=3001; pnpm run start:dev

# macOS/Linux
PORT=3001 pnpm run start:dev
```

### MongoDB connection fails

Confirm the MongoDB process is running and that `MONGODB_URI` points to the correct host, port, and database. In the current starter, database connection will remain unavailable until Mongoose and environment configuration are added.

### `pnpm install` fails

Check the Node.js and pnpm versions, network access to the package registry, and that the lockfile is not being modified by a concurrent install. Retry with `pnpm install --frozen-lockfile` in CI to ensure dependency versions match `pnpm-lock.yaml`.

### Build or tests fail

Install dependencies with `pnpm install`, then rerun the failing command. If a change affects database-backed modules, ensure the test database URI is separate from development and production data.
