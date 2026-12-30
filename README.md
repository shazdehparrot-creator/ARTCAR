# ARTCAR 0.5

Independent rebuild scaffold. No Floot dependency.

## Stack
- Next.js App Router + TypeScript
- PostgreSQL + Prisma
- Auth.js integration to be added with the first authentication milestone
- Telegram Bot API integration after core project workflow

## Requirements
- Node.js 20+
- PostgreSQL 15+

## Local setup
1. Copy `.env.example` to `.env`.
2. Set `DATABASE_URL` to your local PostgreSQL database.
3. Run `npm install`.
4. Run `npx prisma generate`.
5. Run `npx prisma migrate dev --name init`.
6. Run `npm run dev`.

This is the initial source scaffold, not a deployed or production-ready application.
