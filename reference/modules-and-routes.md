# Generated PMS Modules & Routes Reference

Every instance scaffolded by `/building-os` ships the full Next.js 16 + React 19 + Tailwind CSS v4 + Supabase mixed-use super-app proven in production at The Exchange Building (200+ units across 19 floors in Downtown Memphis, TN).

## Authenticated PMS Routes

| Module | Route | Core Capabilities |
|--------|-------|-------------------|
| **Dashboard** | `/pms/dashboard` | Turnover gauge, analog clock, live housekeeping board, arrivals/departures tabs, collision alerts, maintenance pane, rehab pipeline |
| **Front Desk & Arrivals Hub** | `/pms/frontdesk` | 3-tab hub: Operations (PIN status, room readiness, collision banner), Arrivals Hub (bulk import, smart sorting, flag/deny, CSV export), Display Preview |
| **Tape Chart** | `/pms/str/tape-chart` | Gantt calendar (7d / 28d / 6m / 1y / 18m / 2y), drag-to-resize with collision blocking, color-coded sources (Airbnb, VRBO, Booking.com, Direct) |
| **STR Reservations** | `/pms/str/reservations` | Reservation list, status filters, detail drawer |
| **STR Guests** | `/pms/str/guests` | Property-owned guest directory, ID verification, stay history, ratings |
| **STR Channels** | `/pms/str/channels` | iCal calendar sync dashboard (Airbnb, VRBO, Booking.com, Direct) |
| **STR Dynamic Pricing** | `/pms/str/pricing` | Rate calendar with researched local city event overlays and multiplier rules |
| **STR Communications** | `/pms/str/communications` | Pre-arrival, in-stay, and post-stay message templates and logs |
| **LTR Rent Ledger** | `/pms/ltr/rent-ledger` | Per-unit financial ledger, payment recording, PDF ledger export |
| **LTR Tenants** | `/pms/ltr/tenants` | Active tenant directory, 30-day onboarding emphasis, employer & emergency contacts |
| **LTR Leases** | `/pms/ltr/leases` | Active leases, renewal workflows, auto-generated 30-section lease & 19-item addendum PDFs |
| **LTR Collections** | `/pms/ltr/collections` | 4-stage delinquency pipeline (Grace -> Late Fee -> Notice -> Eviction) |
| **LTR Notices** | `/pms/ltr/notices` | Late Notice #1, Late Notice #2 (Final), Collections Demand, Eviction Checklist PDFs |
| **Prospect Leasing** | `/pms/ltr/prospects` | 12-stage Kanban pipeline from New Inquiry through Move-In Ready, screening, Resend email replies, one-click tenant conversion |
| **Housekeeping** | `/pms/housekeeping` | 4-column Kanban (Dirty -> In Progress -> Clean -> Inspected), colored cleaner pegs, OUT/Towels toggles |
| **Maintenance** | `/pms/maintenance` | 3-tier work order triage, severity icons, parts tracking, vendor coordination |
| **Rehab Pipeline** | `/pms/rehab` | 8-stage renovation Kanban from assessment through lease-up with budget tracking |
| **Access Control** | `/pms/access` | UniFi Access lobby PIN provisioning synced to guest reservations |
| **Floor Plan** | `/pms/floor-plan` | Interactive vertical floor-by-floor occupancy and mode inspector |
| **Reports & Analytics** | `/pms/reports` | Occupancy, ADR, RevPAR, direct-vs-OTA fee breakdown, owner statements |

## Standalone Public / Kiosk Routes (No Sidebar)

| Route | Target Device | Purpose |
|-------|---------------|---------|
| `/display` | Lobby Wall TV | Real-time pending arrivals board (Supabase Realtime + 5s fallback), REASSIGN alerts, adjustable font size |
| `/kiosk` | Front-Desk iPad | 3-step self-service guest check-in (`Info -> Rules -> Success`) with `signature_pad` e-signature |
| `/hk-board` | Housekeeping TV | Touch-friendly 4-column Kanban with cross-tab `BroadcastChannel` sync |
| `/maint-request` | QR / Mobile | Public resident & staff maintenance request intake form |
| `/maint-board` | Ops Monitor | Technician work-order dispatch board |
| `/apply` | Web / QR | Public long-term leasing application feeding directly into `/pms/ltr/prospects` |

## Sweep-Line Collision Detection Engine

The collision engine runs globally across Dashboard, Front Desk, Tape Chart, Arrivals Hub, Lobby TV, and Notification Bell:

1. Groups bookings by unit using half-open intervals `[check_in, check_out)` so same-day turnover is always legal.
2. Sorts by check-in and detects overlaps in `O(n log n)` with early termination.
3. Assigns proximity severity: `critical` (<=1 day), `warning` (<=3 days), `info` (>3 days).
4. Determines reassignment priority deterministically: Holds/Blocks stay -> Checked-in guests stay -> Earlier check-in stays.

## State & Data Layer

- **6 Zustand Stores:** PMS Store, Collision Store, Housekeeping Store, Tape Chart Store, Prospect Store, Maintenance Store.
- **Supabase Backend:** 20 PostgreSQL tables, 12 enums, Row-Level Security (RLS) policies, and Realtime subscriptions.
- **Zero-Setup Mock Mode:** Boots immediately with realistic deterministic mock data before any Supabase credentials are configured.
