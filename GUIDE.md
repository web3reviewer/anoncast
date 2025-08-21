# Anonworld Monorepo Guide

## Overview
This monorepo contains:
- apps/anoncast: Next.js 14 web app for anoncast.org
- apps/farcaster: Next.js 14 Farcaster app
- packages/api: Bun + Elysia HTTP API (port 3001)
- packages/db: Database layer using Drizzle ORM (PostgreSQL)
- packages/sdk: TypeScript SDK used by UI and API
- packages/react: Shared React components/hooks for apps
- packages/zk: ZK utilities and circuit build scripts

Tooling:
- Bun for scripts and dev server orchestration
- Docker Compose for local Postgres and Redis
- TypeScript across packages

## Prerequisites
- Node.js 18+ and Bun (install via `curl -fsSL https://bun.sh/install | bash`)
- Docker + Docker Compose

## Environment Variables
Copy `.env.example` to `.env` and fill in values:
- DATABASE_URL: Postgres connection string (e.g., postgres://myuser:mypassword@localhost:5432/mydatabase)
- REDIS_URL: Redis connection string (e.g., redis://localhost:6379)
- SIMPLEHASH_API_KEY: SimpleHash API key
- NEYNAR_API_KEY: Neynar API key
- UPLOAD_API_KEY: Upload API key for image uploads
- NEXT_PUBLIC_API_URL: Public API base URL (e.g., http://localhost:3001)

## Start Dependencies (Postgres + Redis)
```bash
docker compose up -d
```
Postgres is exposed on 5432, Redis on 6379 (see `docker-compose.yml`).

## Install dependencies
From the repo root:
```bash
bun install
```

## Database Setup
Set `DATABASE_URL` in `.env`, then push schema:
```bash
bun run db:push
```

## Run the API (port 3001)
Ensure `REDIS_URL`, `DATABASE_URL`, and other keys are set.
```bash
bun run api:dev
```
The API listens at `http://localhost:3001`.

## Run the Web Apps
Anoncast:
```bash
bun run anoncast
```
Farcaster app:
```bash
bun run farcaster
```

## ZK Utilities (optional)
Build circuits and run proof tests:
```bash
bun run zk:build
bun run zk:test
```

## Notable API Routes
- GET `/feeds/:fid/trending` | GET `/feeds/:fid/new`
- GET `/posts/:hash`
- POST `/posts/reveal`
- POST `/posts/bulk-metadata`
- POST `/merkle-tree`
- GET `/merkle-tree/:credentialId`
- POST `/actions/execute`
- POST `/upload` (multipart/form-data)

## Repo Scripts (root package.json)
- build: Build all packages/apps: `bun run --filter '**' build`
- anoncast: Run anoncast app dev
- farcaster: Run farcaster app dev
- api:dev: Run API in watch mode
- api:start: Run API once
- db:push: Apply DB schema via Drizzle
- zk:build / zk:test: ZK circuits and proof tests

## Tips
- Ensure Docker services are healthy before running API
- Update `NEXT_PUBLIC_API_URL` in apps to point to your API during development
- Use `bunx` or `bun install` in the root to manage dependencies
# Anonworld Monorepo Guide

## Overview
This monorepo contains:
- apps/anoncast: Next.js 14 web app for anoncast.org
- apps/farcaster: Next.js 14 Farcaster app
- packages/api: Bun + Elysia HTTP API (port 3001)
- packages/db: Database layer using Drizzle ORM (PostgreSQL)
- packages/sdk: TypeScript SDK used by UI and API
- packages/react: Shared React components/hooks for apps
- packages/zk: ZK utilities and circuit build scripts

Tooling:
- Bun for scripts and dev server orchestration
- Docker Compose for local Postgres and Redis
- TypeScript across packages

## Prerequisites
- Node.js 18+ and Bun (`curl -fsSL https://bun.sh/install | bash`)
- Docker + Docker Compose

## Environment Variables
Copy `.env.example` to `.env` and fill in values:
- DATABASE_URL: Postgres connection string (e.g., postgres://myuser:mypassword@localhost:5432/mydatabase)
- REDIS_URL: Redis connection string (e.g., redis://localhost:6379)
- SIMPLEHASH_API_KEY: SimpleHash API key
- NEYNAR_API_KEY: Neynar API key
- UPLOAD_API_KEY: Upload API key for image uploads
- NEXT_PUBLIC_API_URL: Public API base URL (e.g., http://localhost:3001)

## Start Dependencies (Postgres + Redis)
```
docker compose up -d
```
Postgres is exposed on 5432, Redis on 6379 (see docker-compose.yml).

## Database Setup
Set `DATABASE_URL` in `.env`, then push schema:
```
bun run db:push
```

## Run the API (port 3001)
Ensure `REDIS_URL`, `DATABASE_URL`, and other keys are set.
```
bun run api:dev
```
The API listens on http://localhost:3001.

## Run the Web Apps
Anoncast:
```
bun run anoncast
```
Farcaster app:
```
bun run farcaster
```

## ZK Utilities (optional)
Build circuits and run proof tests:
```
bun run zk:build
bun run zk:test
```

## Notable API Routes
- GET /feeds/:fid/trending | /feeds/:fid/new
- GET /posts/:hash
- POST /posts/reveal
- POST /posts/bulk-metadata
- POST /merkle-tree
- GET /merkle-tree/:credentialId
- POST /actions/execute
- POST /upload (multipart/form-data)

## Repo Scripts (root package.json)
- build: Build all packages/apps: `bun run --filter '**' build`
- anoncast: Run anoncast app dev
- farcaster: Run farcaster app dev
- api:dev: Run API in watch mode
- api:start: Run API once
- db:push: Apply DB schema via Drizzle
- zk:build / zk:test: ZK circuits and proof tests

## Tips
- Use `bunx` or `bun install` as needed to install deps (Bun reads package.json in each workspace)
- Ensure Docker services are healthy before running API
- Update `NEXT_PUBLIC_API_URL` in apps to point to your API during development
