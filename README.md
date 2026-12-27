# SOGO (Sadza on the Go) — Complete ERP & Customer Website
Build date: 27 December 2026

## Included Files
- `index.html` — Customer website (aligned to SOGO crimson `#C81E1E` / espresso `#221614` / `#1B1110` theme; WhatsApp ordering, cart drawer, live Supabase sync, and staff admin link).
- `till/index.html` — Complete Till & Back-Office ERP (all 31 routes, role-based access, offline outbox, receipts/printing, stock/kitchen/bar/empties, purchasing, payroll, accounting, audit log, and customisation).
- `logo.png`, `logo-sm.png`, `favicon-64.png`, `apple-touch-icon.png` — Brand assets (in root and `till/`).
- `.nojekyll` — Included for direct GitHub Pages hosting.

## Key Enhancements in This Final Package
- **Unified SOGO Design System:** Espresso sidebar, crimson header & primary actions, crisp surfaces, semantic badges, uniform inputs/banners, collapsible sidebar, breadcrumb & sync popover, and user menu.
- **Themes, Modes & Display:** 6 dynamic colour themes, distinct Modern vs Classic styles, persistent Dark mode (with automatic light printing), persistent Compact density toggle (preserving large Till touch targets), and full-screen high-contrast Kitchen Display Mode (KDS) on `#orders` and `#kitchen`.
- **Upgraded Screens & Controls:** Responsive split Sign-in screen, polished modals with quick-tender pills (`Exact`, USD notes, ZiG notes), rich empty states, balanced Settings sub-pages, wrapping 12-tab bar on `#settings`, stacked `Download report` dropdown (Export CSV + Print/PDF), `#till` search + `sessionStorage` unsent-ticket recovery, `#stocktake` filters & progress counter, and `#audit` filters with real actor names.
- **Operational Hardening & Compliance:**
  - Customer/order-tracked refundable bottle deposits (customer name required at sale, open deposits list with 1-tap `Use`, required reference & date on refund, Manager PIN over configurable bottle threshold, and `Open deposits owed` reconciliation tab on `#empties`).
  - Live ZiG exchange rate display & Admin/Accountant (`owner`/`manager`) editing directly from `#till`, `#pay-modal`, and `#close`; proper ZiG validation and dual ZiG/USD change calculation.
  - Manager approval enforced on `#orders` voids (matching `#sales`), optional Blind cash-up mode, unpaid-order close guard, mandatory gap explanation on `#close`, required reasons on waste/expenses/advances, safe default expense category, and `#kitchen` `issue_to_kitchen` / `waste_today` fixes.
  - Fixed `Insights` CSV exports (`Price check` and `Daily summary`).

## How to Host (No Build Step Needed)
Upload the contents of `SOGO_ERP_Final/` to any static web host (GitHub Pages, Netlify, Webzim, cPanel `public_html`, etc.).
Keep the `till/` folder next to `index.html`.
- Customer website: `/`
- Till & back office: `/till/`

Data lives in the configured SOGO Supabase project, so every deployed copy shares the same live database.

## Preview / Demo Mode (Sample Data — Nothing Saved)
Open `/till/` with a query parameter to explore each role:
- Owner / MD: `/till/?demo=owner`
- Accountant / Manager: `/till/?demo=manager`
- Till operator: `/till/?demo=till`
- Kitchen: `/till/?demo=kitchen`
- Bar: `/till/?demo=bar`
