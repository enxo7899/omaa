# omaa: B2B ordering and loyalty demo for a wholesaler, its sales agents and its shop clients

A clickable demo of how a wholesaler could take orders and run a spend-based loyalty programme for the shops it supplies. Sales agents log orders on visits, shops order for themselves from a catalogue, and both can see how close a shop is to the next discount tier and which purchases are about to stop counting.

**Live demo: https://omaa-lake.vercel.app** (pick a role: agent, client, or the owner link underneath)

*All people, shops, products and orders are invented demo data. Nothing is sent to a server.*

## What it does

| Role | Screens |
|---|---|
| Owner | Overview, sales agents, clients and client detail, log a sale, loyalty rules (window length, tier thresholds and discounts) |
| Agent | Own clients and client detail, inbox to approve or reject orders placed by shops (with the tier each order would bring), log a sale for a client |
| Client (shop) | Home with loyalty progress, catalogue and cart, orders, account; a celebration when an order moves the shop up a tier |

Albanian is the default language; English is available from the language switch.

## How the loyalty works

- A shop's tier depends on what it has spent in a rolling 90-day window. The demo has three tiers: Bronz from 50,000 Lek (5% off), Argjend from 100,000 Lek (10%) and Ar from 200,000 Lek (15%). The owner can change all of these.
- Each purchase leaves the window 90 days after it was made, so the app lists the purchases that are about to expire and warns when an expiry would drop the shop a tier.
- The cart shows which tier the shop would reach with the current order before it is placed.
- The rules are pure functions in `src/lib/loyalty.ts`; the demo uses a fixed "today" (`src/lib/data/config.ts`) so the seeded data always tells the same story.

## How it is built

- The UI only talks to a `Repository` interface (`src/lib/data/repository.ts`). The demo implementation is in memory, with simulated network delays; a real backend would implement the same interface.
- The demo state lives in `sessionStorage`, so a refresh keeps your changes and a new tab starts clean. The account pages and the owner's rules page have demo tools: reset the data, slow down every request, or make the next save fail, to show the loading and error states.
- `scripts/check-seed.ts` prints each seeded client's spend, tier and next expiry; `scripts/flows.mjs` and `scripts/shots.mjs` walk the main flows in Playwright and take screenshots (run them against `npm run dev`).

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui (Radix), Sonner. Deployed on Vercel.

## Run it

```bash
npm install
npm run dev     # http://localhost:3000
npm run build
```

## Limits

Front end only: no real accounts or authentication (choosing a role is the login), no database, no payments.
