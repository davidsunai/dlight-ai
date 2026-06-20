DLiGHT AI GEN - Monorepo
=========================
Overview
- Frontend: apps/web (React + TS + Tailwind)
- Backend API: apps/api (Node.js + Express + TS)
- Workers: apps/workers (BullMQ + adapters)
- Shared types: packages/common
- DB: Prisma schema in packages/prisma

Quickstart (local dev)
1. Install pnpm and dependencies: pnpm install
2. Start dev db & redis with docker-compose (see docs)
3. Start api: pnpm --filter @dlight/api dev
4. Start web: pnpm --filter @dlight/web dev
