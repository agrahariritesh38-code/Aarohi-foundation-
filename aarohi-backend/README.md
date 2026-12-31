# Aarohi Foundation Backend

TypeScript backend architecture for Aarohi Foundation.

## Requirements

- Node.js 22 or a compatible supported LTS release
- npm
- PostgreSQL
- Redis (when background jobs are enabled)

## Setup

1. Install dependencies: `npm install`
2. Copy `.env.example` to `.env`.
3. Set your local PostgreSQL connection in `.env`.
4. Generate Prisma Client: `npm run db:generate`
5. Apply your initial database migration when your Prisma schema is ready.
6. Start development: `npm run dev`

## Scripts

- `npm run dev` — development server
- `npm run build` — TypeScript build
- `npm start` — run compiled server
- `npm run typecheck` — type-check without emitting files
- `npm test` — run tests

## Security

Never commit `.env`, real credentials, access tokens, private keys, or
real beneficiary medical records. Validate requests and enforce
authentication, authorization, and consent checks before exposing data.

## Status

Architecture scaffold. Business modules and production integrations
must be implemented and tested before deployment.
