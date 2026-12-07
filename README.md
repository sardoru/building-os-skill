<p align="center">
  <img src="assets/hero-banner.png" alt="Building OS - Your Rooms. Your Guests. Zero Middlemen." width="100%" />
</p>

<h1 align="center">Building OS - Claude Code Skill</h1>

<p align="center">
  <strong>Scaffold a complete, production-ready mixed-use Property Management System (PMS) and AI-agent discovery layer for any hotel, inn, or multi-unit building in one Claude Code command.</strong>
</p>

<p align="center">
  <a href="https://www.building-os.io"><img src="https://img.shields.io/badge/Website-building--os.io-E29A2B?style=flat-square&labelColor=141619" alt="Website" /></a>
  <a href="https://github.com/sardoru/building-os"><img src="https://img.shields.io/badge/Template-sardoru%2Fbuilding--os-F2EFE9?style=flat-square&labelColor=141619" alt="Template Repo" /></a>
  <a href="https://www.hotelmcp.org/about"><img src="https://img.shields.io/badge/Alliance-ADAPT%20(hotelmcp.org)-E29A2B?style=flat-square&labelColor=141619" alt="ADAPT Alliance" /></a>
  <img src="https://img.shields.io/badge/Stack-Next.js%2016%20%C2%B7%20React%2019%20%C2%B7%20Supabase-B0B3B9?style=flat-square&labelColor=141619" alt="Tech Stack" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-B0B3B9?style=flat-square&labelColor=141619" alt="MIT License" /></a>
</p>

---

## Table of Contents

- [Overview](#overview)
- [Installation](#installation)
- [Quick Start & CLI Reference](#quick-start--cli-reference)
- [How the Skill Works (8-Stage Pipeline)](#how-the-skill-works-8-stage-pipeline)
- [3-Round Interactive Property Interview](#3-round-interactive-property-interview)
- [Single-File Property Configuration](#single-file-property-configuration)
- [Generated PMS Architecture & Modules](#generated-pms-architecture--modules)
- [AI-Agent Direct Distribution (MCP, CLI, REST, hotel.md)](#ai-agent-direct-distribution-mcp-cli-rest-hotelmd)
- [BookLocal Economics](#booklocal-economics)
- [Live Production Reference: The Exchange, Memphis](#live-production-reference-the-exchange-memphis)
- [Repository Contents](#repository-contents)
- [Post-Scaffold Deployment & Environment Setup](#post-scaffold-deployment--environment-setup)
- [Troubleshooting](#troubleshooting)
- [Links & Community](#links--community)

---

## Overview

Most hospitality software forces properties into one rigid box: either a legacy hotel PMS, an apartment ledger, or a short-term rental channel manager. **Building OS** unifies all of them into a single deterministic operating system where every unit's revenue mode (`STR`, `LTR`, `WTW`, `Rehab`) is a dynamic attribute, and every room is natively discoverable by AI travel agents via **MCP**, **CLI**, **REST API**, and **`.well-known/hotel.md`**.

This repository packages the official **Claude Code skill** (`/building-os`) that takes any property name, city, floor count, and unit count and turns it into a fully configured, build-verified **Next.js 16 + React 19 + Tailwind CSS v4 + Supabase** PMS repository ready to preview locally or deploy to Vercel.

<p align="center">
  <img src="assets/skill-installer.png" alt="Building OS Claude Code Skill Installer Console" width="100%" />
</p>

### What You Get Out of the Box

- **One typed config file (`src/config/property.ts`)** driving the entire building's floors, room tiers, pricing rules, researched city event multipliers, kiosk house rules, and state legal templates.
- **Full mixed-use PMS super-app** with Dashboard, Front Desk & Arrivals Hub, Gantt Tape Chart, Sweep-Line Collision Detection, Housekeeping Kanban, 3-Tier Maintenance, 8-Stage Rehab Pipeline, 12-Stage Prospect Leasing, Rent Ledger, Automated PDF Leases/Notices, and UniFi Access PIN provisioning.
- **6 standalone public / kiosk views** (`/display` lobby TV, `/kiosk` iPad check-in with e-signature, `/hk-board` touchscreen housekeeping board, `/maint-request`, `/maint-board`, and `/apply`).
- **Zero-setup deterministic mock mode** so the generated app boots and demos immediately before connecting Supabase.
- **Optional AI-agent discovery scaffolding** (`/.well-known/hotel.md` and `/.well-known/mcp.json`) aligned with the **ADAPT Alliance** ([hotelmcp.org](https://www.hotelmcp.org/about)) open direct-booking standard.

---

## Installation

### Option 1: Install via Git (Recommended)

Clone directly into your global Claude Code skills directory so `/building-os` is available in every workspace:

```bash
git clone https://github.com/sardoru/building-os-skill.git ~/.claude/skills/building-os
```

To pull future updates:

```bash
git -C ~/.claude/skills/building-os pull
```

### Option 2: Install via Direct Zip Bundle

```bash
curl -L https://www.building-os.io/building-os-skill.zip -o building-os-skill.zip
unzip building-os-skill.zip -d ~/.claude/skills/building-os/
rm building-os-skill.zip
```

### Option 3: Project-Scoped Skill

Check the skill into an existing repository for your whole team:

```bash
git clone https://github.com/sardoru/building-os-skill.git .claude/skills/building-os
```

### Prerequisites

| Tool | Purpose |
|------|---------|
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | Runs the `/building-os` slash command and interactive interview |
| [GitHub CLI (`gh`)](https://cli.github.com/) | Clones `sardoru/building-os` and optionally creates the new property repo |
| Node.js `18.17+` & `npm` | Installs dependencies and verifies `npx next build` |
| [Vercel CLI](https://vercel.com/cli) *(optional)* | One-command production deployment (`vercel --prod`) |

---

## Quick Start & CLI Reference

Invoke the skill directly inside Claude Code using `/building-os`, or describe your building in plain English (`"scaffold building OS for a 45-unit boutique hotel in Austin"`):

```bash
/building-os "The Paramount" --city Nashville --state TN --floors 12 --units 144
```

### Argument Reference

| Flag | Required | Example | Default |
|------|----------|---------|---------|
| `"Property Name"` | Yes | `"The Paramount"` | Prompted via `AskUserQuestion` |
| `--city` | Yes | `Nashville` | Prompted |
| `--state` | Yes | `TN` | Prompted |
| `--floors` | Yes | `12` | Prompted |
| `--units` | Yes | `144` | Prompted |
| `--address` | No | `"123 Broadway"` | `"TBD"` |
| `--zip` | No | `37201` | `"00000"` |
| `--timezone` | No | `America/Chicago` | `"America/Chicago"` |

### Real-World Invocation Examples

**1. Mixed-use downtown hotel & extended-stay tower:**
```bash
/building-os "The Paramount" --city Nashville --state TN --floors 12 --units 144 --address "410 Broadway" --zip 37201
```

**2. Independent boutique inn:**
```bash
/building-os "Harbor House Inn" --city Savannah --state GA --floors 4 --units 28 --timezone America/New_York
```

**3. Natural-language trigger (no flags required):**
```text
Spin up a new Building OS PMS for our 60-unit mixed-use STR and corporate-stay building in Chattanooga, TN across 6 floors.
```

---

## How the Skill Works (8-Stage Pipeline)

When invoked, Claude executes a deterministic 8-stage workflow that guarantees a compiling, git-initialized Next.js 16 project tailored to your building:

```mermaid
flowchart TD
    A["1. Parse CLI Arguments<br/>name, city, state, floors, units"] --> B["2. 3-Round Interactive Interview<br/>Layout · Pricing · Legal & Branding"]
    B --> C["3. Clone Template Repo<br/>gh repo clone sardoru/building-os<br/>Strip history & git init main"]
    C --> D["4. Generate src/config/property.ts<br/>Typed floors, modes, rates, 8-12 local events"]
    D --> E["5. Wire Project Metadata<br/>package.json · .env.local · optional hotel.md & mcp.json"]
    E --> F["6. Install & Verify Build<br/>npm install && npx next build"]
    F -->|Build Error| G["Auto-Inspect & Repair Config"]
    G --> F
    F -->|Build Passes| H["7. Initial Git Commit<br/>Clean main branch ready to push"]
    H --> I["8. Optional Publish<br/>gh repo create & vercel --prod"]
```

---

## 3-Round Interactive Property Interview

Rather than dumping a 40-field YAML form on you, the skill gathers operational specifics in three focused rounds (maximum 4 questions per round) and fills in proven defaults for anything you skip:

| Round | Focus | Questions Collected | Smart Defaults |
|-------|-------|---------------------|----------------|
| **Round 1** | Unit Layout & Modes | Units per floor, bedroom mix (Studio/1BR/2BR/3BR), special units (penthouses, two-story lofts, merged units), floor mode split (`STR` / `LTR` / `WTW`) | Even distribution across floors and modes |
| **Round 2** | Pricing, Ops & AI Discovery | Base nightly rates, base monthly rents, check-in/out times, cleaning fee, tax %, management fee %, opt-in for `/.well-known/hotel.md` & `/.well-known/mcp.json` | Studio `$89/nt` to 4BR `$350/nt`, `+$5/fl` elevation premium, `15:00`/`11:00`, `9.75%` tax |
| **Round 3** | Identity & Legal | Owner entity name, management entity name, brand hex color, state eviction / landlord-tenant statute | `#E29A2B` primary accent, standard state placeholders |

In Step 4, Claude also researches your property's city and automatically generates **8-12 local demand events** (major sports games, music festivals, conventions, and holiday weekends) with `expectedDemand` tiers and dynamic `rateMultiplier` values.

---

## Single-File Property Configuration

The entire scaffolded application reads from one strongly typed configuration module: `src/config/property.ts`. See [reference/property-config-schema.md](reference/property-config-schema.md) for the complete interface specification.

```ts
export const property: PropertyConfig = {
  id: "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  name: "The Paramount",
  shortName: "Paramount",
  appName: "ParamountPMS",

  address: "410 Broadway",
  city: "Nashville",
  state: "Tennessee",
  stateCode: "TN",
  zip: "37201",
  timezone: "America/Chicago",

  totalFloors: 12,
  totalUnits: 144,
  floors: [
    { number: 2, label: "Floor 2", type: "residential", defaultMode: "ltr", unitsPerFloor: 12 },
    { number: 6, label: "Floor 6", type: "residential", defaultMode: "wtw", unitsPerFloor: 12 },
    { number: 10, label: "Floor 10", type: "residential", defaultMode: "str", unitsPerFloor: 12 },
  ],
  specialUnits: [
    {
      unitNumber: "PH-1201",
      bedrooms: 3,
      bathrooms: 3,
      sqft: 2450,
      mode: "str",
      isLoft: true,
      baseNightlyRate: 525,
      baseMonthlyRent: 6800,
    },
  ],
  events: [
    {
      name: "CMA Fest",
      startDate: "2026-06-04",
      endDate: "2026-06-07",
      category: "festival",
      expectedDemand: "very_high",
      rateMultiplier: 1.65,
    },
  ],
  // ...pricing, operations, rules, legal, branding, local
};
```

---

## Generated PMS Architecture & Modules

Every scaffolded property inherits the full Next.js 16 super-app from `sardoru/building-os`:

```mermaid
flowchart TB
    Gate["Session-Based Access Gate"]

    subgraph Surfaces["Operator & Public Surfaces"]
        Dash["Dashboard<br/>/pms/dashboard"]
        FD["Front Desk & Arrivals Hub<br/>/pms/frontdesk"]
        TC["Gantt Tape Chart<br/>/pms/str/tape-chart"]
        Kiosks["Standalone Screens (No Sidebar)<br/>/display · /kiosk · /hk-board<br/>/maint-request · /maint-board · /apply"]
    end

    subgraph Domain["Mixed-Use Operational Modules"]
        STR["STR Engine<br/>Reservations · Guests · iCal<br/>Dynamic Pricing · Comms"]
        LTR["LTR & Leasing Engine<br/>12-Stage Prospects · Rent Ledger<br/>Collections · PDF Leases & Notices"]
        OPS["Floor Operations<br/>Housekeeping Kanban · 3-Tier Maint<br/>8-Stage Rehab · Floor Plan · Reports"]
    end

    subgraph Core["Deterministic State & Collision Core"]
        Stores["6 Zustand Stores<br/>PMS · Collision · HK · Tape Chart · Prospect · Maint"]
        Sweep["Sweep-Line Collision Engine<br/>Half-open intervals [check_in, check_out)"]
    end

    subgraph Infra["Backend & Hardware Integrations"]
        SB["Supabase (PostgreSQL + Realtime + Auth)<br/>20 Tables · 12 Enums · RLS"]
        HW["UniFi Access PINs · iCal Sync · Resend · Slack"]
    end

    Gate --> Surfaces
    Surfaces --> Domain
    Domain --> Core
    Core --> Infra
```

### Highlights of the Built-In Modules

- **Sweep-Line Collision Detection:** Automatically catches overlapping unit bookings across half-open `[check_in, check_out)` intervals (allowing same-day turnovers), flags severity (`critical` / `warning` / `info`), and surfaces `REASSIGN` badges across Dashboard, Front Desk, Tape Chart, Lobby TV, and notifications.
- **Interactive Gantt Tape Chart:** 7-day through 2-year zoom ranges, color-coded booking sources, drag-to-resize with collision prevention, and instant empty-cell booking creation.
- **Standalone Lobby & Floor Displays:** Full-screen `/display` lobby arrivals TV with Realtime updates, `/kiosk` iPad self-check-in with rules sign-off and `signature_pad`, and `/hk-board` touchscreen housekeeping Kanban synced via `BroadcastChannel`.
- **Full LTR & Leasing Pipeline:** Public `/apply` intake form feeding a 12-stage drag-and-drop Kanban with auto-generated 30-section lease agreements, 19-item addendums, welcome packages, and 4-stage delinquency PDF notices.

See [reference/modules-and-routes.md](reference/modules-and-routes.md) for the complete route directory.

---

## AI-Agent Direct Distribution (MCP, CLI, REST, hotel.md)

Building OS replaces the 5-to-7 intermediary legacy OTA stack (Metasearch -> OTAs -> Channel Manager / GDS Switch -> Legacy PMS -> VCC Payments) with a direct, open protocol layer so AI travel agents book straight with your property.

```mermaid
sequenceDiagram
    actor Traveler
    participant Agent as AI Agent (Claude / ChatGPT / Perplexity)
    participant Discovery as Property Discovery (/.well-known/mcp.json & hotel.md)
    participant PMS as Scaffolded Building OS PMS
    participant Door as UniFi Access Controller

    Traveler->>Agent: "Find a boutique hotel in Nashville for Mar 15-18"
    Agent->>Discovery: Read /.well-known/mcp.json & hotel.md
    Discovery-->>Agent: Real-time room types, direct rates, policies
    Agent->>PMS: search_availability(city, check_in, check_out, guests)
    PMS-->>Agent: King Suite $189/nt · Direct · <8% max commission
    Traveler->>Agent: "Book the King Suite"
    Agent->>PMS: create_booking(property, room_type, guest)
    PMS->>Door: Provision time-bound guest lobby PIN
    PMS-->>Traveler: Confirmation + PIN · 100% guest data owned by property
```

<p align="center">
  <img src="assets/protocol-workbench.png" alt="Building OS Live AI Agent Simulator and Protocol Console" width="100%" />
</p>

See [reference/agentic-discovery.md](reference/agentic-discovery.md), [templates/hotel.md.template](templates/hotel.md.template), and [templates/mcp.json.template](templates/mcp.json.template) to publish live discovery endpoints on your property domain.

---

## BookLocal Economics

When guests book through traditional OTAs, **15-25%** of room revenue leaves the property and local community, while OTAs enforce Rate Parity, Last Available Room clauses, and guest email masking. Building OS caps commissions **under 8%** with programmable direct settlement and **100% guest data ownership**.

<p align="center">
  <img src="assets/commission-calculator.png" alt="BookLocal Interactive OTA vs Building OS Commission Savings Calculator" width="100%" />
</p>

---

## Live Production Reference: The Exchange, Memphis

The Building OS template (`sardoru/building-os`) was built by an active owner-operator and runs live at **The Exchange Building** in Downtown Memphis, TN (Est. 1910):

- **200+ units across 19 floors** operating simultaneously across Short-Term Rentals (`~104`), Long-Term Leases (`~55`), Week-to-Week flexible corporate stays (`~39`), and an active Rehab pipeline.
- **14 Memphis event pricing multipliers**, sweep-line collision prevention, self-service lobby kiosk, arrivals TV display, housekeeping Kanban board, and automated UniFi Access keyless guest PINs.

<p align="center">
  <img src="assets/exchange-memphis-pilot.webp" alt="The Exchange Building in Downtown Memphis at dusk" width="100%" />
</p>

---

## Repository Contents

```text
building-os-skill/
├── SKILL.md                             # User-invocable Claude Code skill (/building-os)
├── README.md                            # Complete documentation, diagrams, and walkthroughs
├── LICENSE                              # MIT License
├── reference/
│   ├── property-config-schema.md        # Full PropertyConfig TypeScript interface & defaults
│   ├── modules-and-routes.md            # Every authenticated PMS route & standalone kiosk URL
│   └── agentic-discovery.md             # /.well-known/hotel.md, mcp.json, and llms.txt spec
├── templates/
│   ├── env.example                      # Annotated .env.local template
│   ├── hotel.md.template                # Starter agentic markdown booking sheet
│   └── mcp.json.template                # Starter MCP tool descriptor
└── assets/
    ├── hero-banner.png                  # Building OS Solari Dispatch hero card
    ├── skill-installer.png              # Claude Code skill installer panel
    ├── protocol-workbench.png           # Live AI-agent MCP/CLI/REST simulator
    ├── commission-calculator.png        # BookLocal interactive commission calculator
    └── exchange-memphis-pilot.webp      # Downtown Memphis live pilot architectural plate
```

---

## Post-Scaffold Deployment & Environment Setup

After `/building-os` finishes building your new property directory (`~/PMS-ARRIVALS/<property-slug>-pms`):

1. **Preview immediately (zero database required):**
   ```bash
   cd ~/PMS-ARRIVALS/the-paramount-pms
   npm run dev
   # Open http://localhost:3000/pms/dashboard
   ```
2. **Connect Supabase for live persistence & Realtime:**
   Copy [templates/env.example](templates/env.example) to `.env.local`, add your `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`, then push migrations:
   ```bash
   npx supabase db push
   ```
   Optional integration secrets (`SLACK_WEBHOOK_URL`, `RESEND_API_KEY`, `UNIFI_ACCESS_API_TOKEN`) are server-side only (never prefix with `NEXT_PUBLIC_`) and must only be accessed from server-side Next.js Route Handlers (e.g. `app/api/alerts/slack/route.ts`) or Server Actions.
3. **Fine-tune dynamic pricing events:**
   Review the 8-12 generated city events and `rateMultiplier` curves inside `src/config/property.ts`.
4. **Deploy to production:**
   ```bash
   vercel --prod
   ```

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| `gh repo clone sardoru/building-os` fails | GitHub CLI not authenticated or template access missing | Run `gh auth status` and `gh auth login`, then retry |
| `npx next build` fails with TypeScript error in `property.ts` | Trailing syntax error, invalid `UnitMode`, or malformed date in `events[]` | Ensure every `defaultMode` / `mode` is `"str" \| "ltr" \| "wtw" \| "rehab"` and every event date uses `YYYY-MM-DD` |
| App boots with sample data after adding `.env.local` | Dev server was not restarted after editing `.env.local` or migrations not pushed | Restart `npm run dev` and run `npx supabase db push` |
| `/building-os` slash command does not appear in Claude Code | Skill folder missing `SKILL.md` at top level | Confirm `~/.claude/skills/building-os/SKILL.md` exists and restart Claude Code |

---

## Links & Community

- **Building OS Platform & Early Access:** [https://www.building-os.io](https://www.building-os.io)
- **Live Agentic Endpoints:** [`/llms.txt`](https://www.building-os.io/llms.txt) · [`/.well-known/hotel.md`](https://www.building-os.io/.well-known/hotel.md) · [`/.well-known/mcp.json`](https://www.building-os.io/.well-known/mcp.json)
- **PMS Template Repository:** [https://github.com/sardoru/building-os](https://github.com/sardoru/building-os)
- **ADAPT Alliance:** Contributing member of [ADAPT (hotelmcp.org)](https://www.hotelmcp.org/about) - Alliance for Direct Accommodation Protocol & Technology (UNA)
- **Contact:** [bek@membnb.com](mailto:bek@membnb.com)

*Built in Memphis, TN.*
