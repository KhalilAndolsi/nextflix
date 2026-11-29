# AGENTS.md

## Project

Nextflix — Next.js 15 (App Router) movie/TV frontend using TMDB data and embedded playback. Auth-backed library (watchlist/favorites/history), search, and series season/episode navigation.

## Commands

- `npm run dev` / `npm run build` / `npm run start` — Next.js (Turbopack) dev/build/prod
- `npm run dev:vinext` — vinext/Vite dev server (port 3001)
- `npm run build:vinext` — vinext production build
- `npm run start:vinext` — preview built vinext Worker locally
- `npm run deploy:vinext` / `npm run deploy` — deploy to Cloudflare Workers via `vinext-cloudflare`
- `npm run lint` — ESLint (`next lint`)
- `npm run db:migrate` — Prisma migrations (`prisma migrate dev`)
- `npx tsc --noEmit` — typecheck (no `typecheck` script)

`npm install` runs `prisma generate` via `postinstall`. No test framework is configured.

## Environment

Copy `.env.exapmle` (typo in filename) to `.env`.

- Required: `TMDB_API_TOKEN`, `DATABASE_URL`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`
- Optional: `NEXT_PUBLIC_SITE_URL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `RESEND_API_KEY`, `RESEND_FROM_DOMAIN`

`TMDB_API_TOKEN` is used server-side by `utils/http.ts` (Bearer). OTP email sends only when both `RESEND_API_KEY` and `RESEND_FROM_DOMAIN` are set; otherwise `lib/email.tsx` logs the OTP to the server console. `.env.exapmle` currently omits the RESEND vars.

## Architecture

- **App Router**: `(root)` wraps pages in Header/Footer; `(auth)` for sign-in/sign-up. Server components by default; client components opt in with `"use client"`.
- **TMDB layer**: `data/tmdb.ts` is `import "server-only"`; never import it into client components. All TMDB calls go through `utils/http.ts` (axios, 30s timeout, Bearer token, retries on ECONNRESET/ECONNABORTED/ETIMEDOUT, 5xx, or network errors, up to 2 retries with backoff).
- **Auth**: better-auth + Prisma adapter (`lib/auth.ts`), email/password, email OTP plugin (6-digit, 300s, `disableSignUp: true`, `sendVerificationOnSignUp: true`), Google OAuth only when both Google env vars are set, cookie session cache (5 min), `nextCookies()` plugin.
- **Database**: Prisma 7 + PostgreSQL. Schema in `prisma/schema.prisma`; config in `prisma7.config.ts`; generated client output is `generated/prisma` and imported as `@/generated/prisma/*`. Runtime client uses `@prisma/adapter-pg` in `lib/prisma.ts`. Models: `User`, `UserMedia` (`MediaKind`: WATCHLIST/FAVORITE/HISTORY), `Session`, `Account`, `Verification`. `UserMedia` unique `[userId, mediaType, mediaId, kind]`.
- **Server actions / boundaries**: `lib/library-actions.ts` is `"use server"`. `lib/revalidate-path.ts` exports `revalidateMyPath` as `"use server"` and is called from client code (`SeriesStreamingController`) — keep the directive.
- **API routes**: `app/api/auth/[...all]` (better-auth), `app/api/search/route.ts`, `app/api/library/history/route.ts`, `app/api/streaming/serie/[id]/season/route.ts`. `search` and `serie/.../season` currently have `export const runtime = "edge"` commented out; keep them edge-compatible/simple if re-enabling.
- **Vinext/Cloudflare**: `vite.config.ts` uses `vinext()` + `@cloudflare/vite-plugin` (RSC env). `cloudflare.config.ts` is the CF deployment source of truth (Worker `nextflix`, entry `vinext/server/fetch-handler`, assets binding). `tsconfig.json` includes `.cloudflare/types`.
- **UI/state**: shadcn/ui (new-york, neutral, CSS variables; `components.json`), Tailwind CSS v4 via `@tailwindcss/postcss` (no `tailwind.config.js`, theme in `app/globals.css`), nuqs for URL query state, Framer Motion + Swiper.

## Key locations

- `app/(root)/movies/_components/` — shared movie/series UI (hero, slides, cover, top-five); series pages reuse these.
- `components/ui/` shadcn primitives; `components/features/` feature components; `components/layout/` Header/Footer.
- `constant/index.tsx` — genre maps; `utils/getGenre.ts` expects `type: 'movies' | 'series'`.
- `types/tmdb.ts` — TMDB types; `lib/site.ts` resolves `NEXT_PUBLIC_SITE_URL`.

## Gotchas

- **Cloudflare runtime blocker (DB)**: `lib/prisma.ts` uses `@prisma/adapter-pg` with a direct Postgres `DATABASE_URL` (node-postgres/TCP). This is not Cloudflare Workers-compatible as-is. Before deploying to Workers, switch to a Workers-compatible Prisma strategy (Hyperdrive + compatible driver, Prisma Accelerate, or another supported adapter) and update auth/db wiring accordingly.
- **Next.js 15 params**: page `params` are `Promise<...>`; always `await params`.
- **Shared movie/series components**: series detail fetches TMDB type `"tv"` but renders components from `app/(root)/movies/_components/`. Do not assume movie-only.
- **Server-only TMDB**: `data/tmdb.ts` must stay server-only.
- **Auth schema coupling**: better-auth expects the Prisma table/field structure in `prisma/schema.prisma`; do not rename auth tables/columns without updating auth config.
- **Prisma generated client**: import from `@/generated/prisma/*`; if types/client are missing, run `npx prisma generate`.
- **Images**: remote hosts allowed in `next.config.ts` are `image.tmdb.org`, `media.themoviedb.org`, `api.dicebear.com`, `lh3.googleusercontent.com`.
- **Path alias**: `@/*` maps to repo root (`tsconfig.json`).
- **Dark theme only**: `suppressHydrationWarning` on `<html>`/`<body>`; `next-themes` present but no theme toggle.
- **Verification**: no CI workflows in repo; use `npm run lint`, `npx tsc --noEmit`, and `npm run build:vinext` before handing off changes.
