# SmartScrap ♻️

**Doorstep scrap pickup with recycling rewards.** Users schedule a pickup, a collector weighs the scrap by category, and the user earns points they can redeem for vouchers.

> **Status:** frontend prototype. All three role apps are built and clickable, running on mock data (`src/lib/mockData.js`). The MySQL schema for the backend is in `schema.sql`.

## Three roles, one app

| Role | Screens |
|---|---|
| **User** | Dashboard, schedule pickup, my pickups, live pickup tracking, wallet, rewards, notifications |
| **Collector** | Dashboard, incoming requests, assigned pickups, earnings |
| **Admin** | Dashboard, waste categories and point rates, rewards catalogue |

## How points work

Each waste category has its own rate (e.g. Plastic 10 pts/kg, Metal 20, E-waste 30). Points from a completed pickup go to the user's wallet. Rewards like grocery and shopping vouchers are redeemed against that balance.

## Data model (`schema.sql`)

10 tables: `users`, `collectors`, `waste_categories`, `pickups`, `pickup_items`, `collector_locations`, `rewards`, `reward_transactions`, `point_transactions`, `notifications`.
Points are tracked as a ledger (`point_transactions`), not a single balance column, so every credit and debit can be audited.

## Tech

Next.js (App Router) · React 19 · React Context for state · lucide-react icons

## Run locally

```bash
npm install
npm run dev
# open http://localhost:3000
```

## Roadmap

- API routes + MySQL wired to the schema
- Real auth with hashed passwords
- Collector GPS tracking from `collector_locations`
