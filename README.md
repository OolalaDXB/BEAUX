# BEAUX

The BEAU building blocks, shared by Oolala's products. Private.

| Package | What it is | First host |
|---|---|---|
| [`packages/ph`](packages/ph) | **BEAU PH** — the payment hub: one contract for every payment rail (Stripe, PayPal, Wise, Aani, bank transfer, cash, SoftPOS handoff, M-PESA / Paynow / Ozow / PayShap boundaries), BEAU FX, and the `beau_ph` Postgres schema that holds requests, attempts, events and reconciliation. | Coach Gari |
| [`packages/facture`](packages/facture) | **FactureX** — e-invoicing core: Factur-X (EN 16931) generation, PDF/A-3, provider contract for approved platforms (iopole, B2Brouter), inbound ingestion. | SILLON |
| [`packages/sentinel`](packages/sentinel) | **Sentinel** — error tracking and monitoring installed into each host: capture and scrubbing (browser, Deno), one problem per fingerprint, triage and regressions, scheduled-job monitors, Web Vitals, uptime, RLS Guard verdicts, version drift. A pure TypeScript core and a SQL schema behind a small host contract; install steps in its README. | SILLON |

The packages do not depend on each other. Linking a payment to an invoice is
a host's job, written in the product that uses both.

State and next steps: [`ROADMAP.md`](ROADMAP.md).

## How a product uses a package

- **Code** — TypeScript that runs unchanged in Deno (Supabase Edge Functions),
  Node 22+ and the browser. A host imports it; nothing is compiled here.
- **Database** — BEAU PH is a *module installed into each host's database*, not a
  central service: its migrations live in `packages/ph/sql/migrations` and keep
  their own version ledger (`beau_ph.schema_versions`), apart from the host's.
  See [`packages/ph/sql/README.md`](packages/ph/sql/README.md).

## Rules

1. A host goes through a package's public surface (its contracts, its SQL
   functions), never into its tables or internals.
2. Nothing secret is ever committed: keys live in the host's deployment secrets.
3. Every change keeps every suite green: `npm test` (TypeScript),
   `npm run test:ph:db` and `npm run test:sentinel:db` (schema rebuilt into a
   throwaway Postgres + contract suite).

## Running the tests

```bash
npm test                                                     # TypeScript, no network
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/postgres npm run test:ph:db   # a THROWAWAY Postgres
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/postgres npm run test:sentinel:db   # same, a THROWAWAY Postgres
```
