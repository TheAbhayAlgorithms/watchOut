# WhereToWatch (`watchOut`)

Movie discovery platform showing which streaming platforms carry a movie in your country via the TMDB `watch/providers` API.

> Disclaimer: WhereToWatch does not host, stream, or scrape video content. All availability data comes from official provider APIs and links out to provider pages.

## Key Features

- **Streaming Availability Search**: Instant typo-tolerant movie search powered by Meilisearch.
- **Provider Ingestion & Workers**: Rate-limited background ingestion and sync jobs using Redis + BullMQ (`npm run worker`) and CLI (`npm run cli`).
- **Multi-Provider Metadata**: Integrates TMDB, Watchmode, and OMDb clients (`src/providers/`).

## Tech Stack

- **Framework**: Next.js 15.1 (App Router), React 19, TypeScript 5.7, Tailwind CSS v4
- **Database & Search**: PostgreSQL 16, Prisma 6, Meilisearch
- **Cache & Queue**: Redis 7 (`ioredis`), BullMQ
- **Testing & Quality**: Vitest, ESLint, Prettier

## Prerequisites

- Node.js 20+ and npm
- Docker (for PostgreSQL, Redis, and Meilisearch via `docker-compose.yml`)

## Installation & Running

```bash
git clone https://github.com/TheAbhayAlgorithms/watchOut.git
cd watchOut
cp .env.example .env
npm install
docker compose up -d
npx prisma generate
npm run dev
```

In a separate terminal, start the BullMQ worker if needed:

```bash
npm run worker
```

Available scripts in `package.json`:

- `npm run dev` / `npm run build` / `npm run start` — Next.js dev, production build, and start
- `npm run worker` — Start BullMQ worker (`tsx src/worker/index.ts`)
- `npm run cli` — Run ingestion/admin CLI (`tsx src/cli/index.ts`)
- `npm run lint` / `npm run typecheck` / `npm run format:check` — Quality checks
- `npm test` — Run Vitest suite (`vitest run`)

## Environment Variables

See `.env.example` (`POSTGRES_*`, `DATABASE_URL`, `DIRECT_URL`, `REDIS_*`, `MEILI_*`, `TMDB_API_KEY`, `TMDB_READ_ACCESS_TOKEN`, `WATCHMODE_API_KEY`, `OMDB_API_KEY`, `NEXT_PUBLIC_APP_URL`, `DEFAULT_COUNTRY`, `LOG_LEVEL`).

## Tests

```bash
npm test
```

## Folder Structure

```text
.
├── prisma/             # Prisma schema
├── src/
│   ├── app/            # Next.js App Router pages and API routes (/api/health)
│   ├── cli/            # CLI commands
│   ├── lib/            # Redis, Meilisearch, and shared clients
│   ├── providers/      # TMDB, Watchmode, and OMDb API clients
│   └── worker/         # BullMQ background worker
├── tests/              # Vitest test suite
├── SUPABASE_SETUP.md   # Supabase setup notes
├── docker-compose.yml  # Local Postgres, Redis, and Meilisearch
└── .env.example        # Environment variable template
```

## Contributing

1. Fork the repository and create a feature branch.
2. Run `npm run typecheck`, `npm run lint`, `npm test`, and `npm run build` before opening a pull request.
