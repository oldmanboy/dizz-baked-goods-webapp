# Project Progress & Session Ledger

## Master Checklist
### Features
- [ ] Update `backend/data/catalog.json` with flat-rate delivery fee configuration (`deliveryFee: 25000`) and optional `stockQuota` per item (per `ADR-005`)
- [ ] Update backend services (`catalogService`, `orderRoutes`, `storageService`) for delivery fee calculation, order tracking by Order Code (`DBG-YYYYMMDD-XXXX`), and protected receipt download (`/api/v1/orders/:token/receipt`)
- [ ] Wire frontend Header "Track My Order" modal and 1-tap "Send Order to Baker on WhatsApp" (`wa.me`) button in `OrderPaymentPage`
- [ ] Verify Vitest unit & integration suite for QRIS math, formula defense, mutex concurrency, and API routes
- [ ] Port `js/engine.js` pure functions (`getDayLaborStats`, `calcBatchEconomics`) from `dizz-baked-goods-production-planner` into `backend/src/services/`

### Bugs & Tech Debt
- [ ] None tracked yet

### Chore & Docs
- [x] Initialize project scaffold with `ai-governance`, `memory` architecture (`ADR-001`–`ADR-005`), backend, and frontend
- [x] Add `.agents/rules/progress-governance.md` and initialize `PROGRESS.md` (ported from `dizz-baked-goods-production-planner` commit `0eeb632`)

## Session Log
### 2026-12-17 — [CHORE] Add progress-governance rule and initialize PROGRESS.md
- **Conversation:** [Apply progress governance from production planner](conversation://v1/default/jetski_remote_agents_3p_devbox/93601b0b-5e21-4193-a556-dc772d0ec12b)
- **Files / Trackers Updated:** `.agents/rules/progress-governance.md`, `PROGRESS.md`
- **Achieved:** Ported `.agents/rules/progress-governance.md` from `oldmanboy/dizz-baked-goods-production-planner` (`0eeb632`) and initialized `PROGRESS.md` with open `ADR-005` / Phase 1 MVP checklist items from `memory/ACTIVE_CONTEXT.md`.
- **Still Missing:** None
- **Next Suggested Action:** Implement `ADR-005` items starting with `backend/data/catalog.json` (`deliveryFee` and optional `stockQuota`) and backend service updates.
