# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

Spliithome is a household-money app (expenses, budgets, trips, loans, savings) forked from [Spliit](https://github.com/spliit-app/spliit). No accounts: anyone with a group's link can use it, optionally behind a per-group password. Next.js App Router, tRPC, Prisma 7 on PostgreSQL, Tailwind 4, shadcn/ui.

## Commands

Requires Node >= 24 and npm >= 11.

```sh
./scripts/start-local-db.sh   # Postgres in Docker; then copy .env.example to .env
npm install                   # postinstall runs `prisma migrate deploy && prisma generate`, so needs the DB
npm ci --ignore-scripts && npx prisma generate   # install without a DB (what CI does)
npm run dev
```

The checks CI runs:

```sh
npm run check-types
npm run lint                  # oxlint; `npx oxlint --fix` removes unused imports
npm run check-formatting      # `npm run prettier` writes the fixes
npm test
```

Single test:

```sh
npx jest src/lib/balances.test.ts
npx jest src/lib/balances.test.ts -t 'name of test' --selectProjects America/Los_Angeles
```

Jest runs every test twice, in a timezone on each side of UTC (`America/Los_Angeles` and `Pacific/Auckland`), to catch date-only bugs.

End-to-end (Playwright against the production image, needs Docker and port 3000 or `E2E_HOST_PORT`):

```sh
npm run e2e                   # build, run, tear down
npm run e2e:up                # keep the stack up, then:
npm run e2e:test -- e2e/core.spec.ts --grep 'title'
npm run e2e:down
```

`npm run perf` benchmarks the main flows and checks query-count and payload budgets (`perf/README.md`, `perf/budgets.ts`).

After editing `prisma/schema.prisma`, create a migration with `npx prisma migrate dev`. The client is generated into `src/generated/prisma` (not committed): import from `@/generated/prisma/client` on the server and `@/generated/prisma/browser` in shared or client code.

## Architecture

### Request path

Pages under `src/app/groups/[groupId]/` are mostly a server `page.tsx` plus a `page.client.tsx` that fetches through tRPC. Routers are in `src/trpc/routers/`, one file per procedure, with a sub-router per feature (`groups.expenses`, `groups.loans`, `groups.savings`, ...). Older group and expense database logic is in `src/lib/api.ts`; newer features query Prisma from their procedures. Pure domain logic (balances, shares, budget, loans, savings, trip merge, recurrence) is in `src/lib/` with tests beside it. superjson carries `Date` and `Prisma.Decimal` across the wire.

### Access control

The group id is the capability to read a group, and a password adds a signed, stateless cookie on top (`lib/group-access.ts`, `lib/group-session.ts`).

- A procedure touching one group must use `groupProcedure` (`src/trpc/init.ts`), not `baseProcedure`.
- A procedure touching a second group, or a list of them, must check each with `canAccessGroup` / `hasGroupSession` (see `trips/merge`, `groups.list`, `balances.forUser`).
- Anything outside tRPC has to check too: the group `layout.tsx` metadata and the CSV/JSON export routes do.
- `Group.passwordHash` is omitted globally by the Prisma client in `lib/prisma.ts`; do not opt back in outside `getGroupPasswordHash`.

### Domain invariants

- Money is an integer in the currency's minor units. Per-participant splits go through `getExpenseShares` (`lib/shares.ts`), which apportions whole units; the expense id seeds who gets the remainder.
- Date-only columns such as `Expense.expenseDate` are UTC midnight. Read them with UTC accessors.
- Loans and their repayments are `Expense` rows with `loanKind` set. They are not shared expenses: queries for lists, balances, counts and exports filter `loanKind: null`, and only the loans router edits them.
- Trip groups (`kind: TRIP`) merge into their parent household group by creating net-balance entries there (`mergedFromGroupId`), removed only by reopening the trip. A merged trip is read-only: writes call `assertGroupWritable`.
- There is no background scheduler. Due recurring expenses are created when expenses are read (`createRecurringExpenses` in `lib/api.ts`), and pending savings contributions when funds are read (`savings/generate.ts`). Both must stay safe under concurrent readers. The one cron route purges deleted groups.
- `CategoryBudget` rows are a history keyed by `effectiveFrom`, so changing a budget never rewrites past months.

### Configuration

Environment variables are validated in `src/lib/env.ts`. Feature flags must be runtime variables, read through `lib/featureFlags.ts`: `NEXT_PUBLIC_*` values are inlined at build time and cannot configure a prebuilt image. A new variable also belongs in `.env.example`, and in the README if operators need it. `scripts/build.env` holds the mock values used to build the Docker image.

### i18n and analytics

- UI strings go through next-intl. `messages/en-US.json` is the source and other locales fall back to it; `es.json` also covers the Spliithome features. The other translations are inherited from upstream Spliit.
- Analytics events and pageviews must never carry group or expense ids; paths go through `anonymizePath` in `src/lib/analytics/`. A new route is untracked until it renders `<TrackPage>`.

## Testing notes

The e2e suite assumes the `en-US` locale, UTC, and a viewport at least 768px wide (narrower swaps dialogs and popovers for drawers). Import `test` and `expect` from `e2e/fixtures.ts`, which seeds the active user and stubs the exchange-rate API.
