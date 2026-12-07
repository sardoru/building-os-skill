---
name: building-os
description: >-
  Scaffold a new Building OS / PMS instance for any hotel or mixed-use property.
  Clones the sardoru/building-os template, collects property details via a
  3-round interview, generates centralized typed config (src/config/property.ts),
  optionally wires AI-agent discovery endpoints (/.well-known/hotel.md,
  /.well-known/mcp.json), and produces a ready-to-deploy Next.js 16 + Supabase app.
  Use when the user says 'new PMS', 'scaffold building OS', 'set up PMS for',
  'create PMS', 'building-os for', 'spin up PMS', or any request to create a
  property management system for a new building.
argument-hint: '"Property Name" --city City --state ST --floors N --units N'
user-invocable: true
tools: Read, Write, Edit, Bash, Glob, Grep, AskUserQuestion
---

# Building OS - Property Management System Scaffold

Create a fully functional mixed-use Property Management System (PMS) instance for any independent hotel, boutique inn, multi-unit STR portfolio, or mixed-use building by cloning the `sardoru/building-os` template and generating a single typed configuration file (`src/config/property.ts`).

For full interface definitions, module routes, and AI-agent discovery specs, read the bundled reference docs as needed:
- `reference/property-config-schema.md` - exact `PropertyConfig` TypeScript schema and defaults
- `reference/modules-and-routes.md` - all PMS routes, public TV/iPad kiosk URLs, and 6 Zustand stores
- `reference/agentic-discovery.md` - `/.well-known/hotel.md`, `/.well-known/mcp.json`, and `/llms.txt` setup
- `templates/env.example` - environment variables for Supabase, timezone, Slack, Resend, and UniFi Access
- `templates/hotel.md.template` - starter agentic booking sheet template
- `templates/mcp.json.template` - starter Model Context Protocol descriptor for `/.well-known/mcp.json`

## 1. Parse Arguments

Extract from the user's command or ask for missing required fields:

| Field | Required | Example | Default |
|-------|----------|---------|---------|
| **name** | yes | `"The Paramount"` | - |
| **city** | yes | `"Nashville"` | - |
| **state** | yes | `"TN"` | - |
| **floors** | yes | `12` | - |
| **units** | yes | `144` | - |
| **address** | no | `"123 Main St"` | `"TBD"` |
| **zip** | no | `"37201"` | `"00000"` |
| **timezone** | no | `"America/Chicago"` | `"America/Chicago"` |

If any required field is missing, use `AskUserQuestion` to collect it before proceeding.

## 2. Collect Property Details

After parsing args, collect operational details using `AskUserQuestion`. Group questions logically (max 4 questions per call). Use sensible defaults for anything the user leaves unspecified.

### Round 1 - Unit Layout
- How many units per floor? (default: `Math.round(units / floors)`)
- Bedroom mix? (studios, 1BR, 2BR, 3BR, or uniform)
- Any special units? (penthouses, two-story lofts, merged units)
- Floor revenue mode assignment? (which floors run STR vs. LTR vs. WTW vs. Rehab)

### Round 2 - Pricing & Operations
- Base nightly rates by bedroom count (Studio / 1BR / 2BR / 3BR)
- Base monthly rents by bedroom count
- Check-in / check-out times (default: `15:00` / `11:00`)
- Cleaning fee, local tax rate, management fee %, and whether to generate AI-agent discovery endpoints (`/.well-known/hotel.md` and `/.well-known/mcp.json`)

### Round 3 - Identity & Legal
- Owner entity name
- Management entity name
- Primary branding color (hex, default: `#E29A2B`)
- State landlord-tenant / eviction statute (if known)

## 3. Clone Template

```bash
# Compute and validate kebab-case slug
SLUG=$(printf '%s\n' "${PROPERTY_NAME:-}" | tr ' ' '-' | tr '[:upper:]' '[:lower:]' | tr -cd 'a-z0-9-\n' | sed 's/--*/-/g; s/^-//; s/-$//')
if [ -z "$SLUG" ]; then
  echo "Error: Property name produced an invalid slug." >&2
  exit 1
fi

# Validate target path does not already exist
TARGET_DIR="${HOME}/PMS-ARRIVALS/${SLUG}-pms"
if [ -e "$TARGET_DIR" ] || [ -L "$TARGET_DIR" ]; then
  echo "Error: Target directory $TARGET_DIR already exists. Aborting to prevent overwriting existing project." >&2
  exit 1
fi

# Clone the Building OS template repository and verify success before modifying .git
mkdir -p "${HOME}/PMS-ARRIVALS" || exit 1
if ! gh repo clone sardoru/building-os "$TARGET_DIR"; then
  echo "Error: Failed to clone sardoru/building-os into $TARGET_DIR." >&2
  exit 1
fi

# Remove template git history and start fresh
rm -rf "$TARGET_DIR/.git" && cd "$TARGET_DIR" && git init && git branch -M main
```

If the slug is invalid, `$TARGET_DIR` already exists, or `gh repo clone` fails, stop immediately—never run `rm -rf "$TARGET_DIR/.git"` unless the clone into a new directory succeeded.

## 4. Generate Property Config

Read the template's `src/config/property.ts` first so all TypeScript interfaces stay 100% aligned (see also `reference/property-config-schema.md`):

```bash
cat "$TARGET_DIR/src/config/property.ts"
```

Replace only the `export const property: PropertyConfig = { ... }` object with the new property's data. Keep every exported TypeScript interface intact.

### Config Sections to Populate

- **Identity:** `id` (fresh UUID), `name`, `shortName`, `appName` (`${shortName}PMS`)
- **Location:** `address`, `city`, `state`, `stateCode`, `zip`, `timezone`
- **Structure:** `totalFloors`, `totalUnits`, `floors[]` array (`{ number, label, type: 'residential', defaultMode, unitsPerFloor }`) split per user preference or evenly across `str` / `ltr` / `wtw`
- **Special Units:** Populate `specialUnits[]` only if the user specified penthouses, lofts, or merged suites
- **Pricing:** User-provided rates or scaled defaults:
  - Studio: `$89/night`, `$1,100/month`
  - 1BR: `$119/night`, `$1,400/month`
  - 2BR: `$159/night`, `$1,900/month`
  - 3BR: `$219/night`, `$2,400/month`
  - 4BR: `$350/night`, `$4,500/month`
  - Floor premium: `$5/night` per floor above base
  - Cleaning: `$85`, Tax: `9.75%`, Platform: `3%`, Mgmt: `25%`, Late: `10%`, Grace: `5 days`
- **Operations:** `checkInTime`, `checkOutTime`, `rentDueDay`, `quietHoursStart`, `quietHoursEnd`
- **Rules:** Standard kiosk sign-in rules (No Smoking, No Parties, Quiet Hours, 24/7 Lobby Recording)
- **Events:** Research and generate 8-12 realistic local demand events for the property's city (holidays, sports, music festivals, conventions) with `expectedDemand` and `rateMultiplier`
- **Legal:** `ownerEntity`, `managementEntity`, `evictionStatute`, `stateLaw`
- **Branding:** `primaryColor`, `metadataBaseUrl` (`https://${SLUG}.vercel.app`), `description`
- **Local:** `areaCode` (accurate for city), `employers` (top 10 local employers), `contractors` (4 realistic vendor placeholders), `complianceVendors` (`fire`, `pest`, `hvac`, `plumbing`)

## 5. Update Project Files & Optional Agentic Discovery

1. **package.json:** Update `"name"` to `${SLUG}-pms`.
2. **.env.local:** Create from `templates/env.example` with placeholder Supabase and optional integration keys (note: the app runs with deterministic mock data before Supabase is connected). Keep `SLACK_WEBHOOK_URL` strictly server-side (never `NEXT_PUBLIC_SLACK_WEBHOOK_URL`) — Slack incoming webhook URLs are sensitive bearer credentials and must not be inlined into client bundles served on public routes (`/kiosk`, `/display`, `/apply`, `/maint-request`). Ensure all Slack alert notifications in the cloned PMS are routed through server-side Next.js Route Handlers (e.g. `app/api/alerts/slack/route.ts`) or Server Actions rather than reading the webhook URL in client components; if any client code references `NEXT_PUBLIC_SLACK_WEBHOOK_URL`, refactor it to dispatch server-side via `SLACK_WEBHOOK_URL`.
3. **Agentic Discovery (recommended):** If the user opted in during Round 2, generate both `public/.well-known/hotel.md` (from `templates/hotel.md.template`) and `public/.well-known/mcp.json` (from `templates/mcp.json.template`) so the `/.well-known/mcp.json` reference in `hotel.md` resolves without a 404 (see `reference/agentic-discovery.md`). Populate all template placeholders systematically from `src/config/property.ts`:
   - `{{PROPERTY_NAME}}` -> `property.name` (JSON-escaped in `mcp.json`)
   - `{{DOMAIN}}` -> `metadataBaseUrl` (without a trailing slash, e.g., `https://${SLUG}.vercel.app`)
   - `{{BOOKING_URL}}` -> user-provided direct booking URL, or `metadataBaseUrl` by default
   - `{{ADDRESS}}`, `{{CITY}}`, `{{STATE}}`, `{{ZIP}}`, `{{TOTAL_UNITS}}`, `{{TOTAL_FLOORS}}`, `{{MODES}}` (comma-separated active floor modes), `{{STUDIO_NIGHTLY}}` / `{{STUDIO_MONTHLY}}`, `{{ONE_BED_NIGHTLY}}` / `{{ONE_BED_MONTHLY}}`, `{{TWO_BED_NIGHTLY}}` / `{{TWO_BED_MONTHLY}}`, `{{CHECK_IN_TIME}}`, `{{CHECK_OUT_TIME}}` -> corresponding values from `src/config/property.ts`

## 6. Install & Build Verification

```bash
cd "$TARGET_DIR"
npm install
npx next build
```

If `next build` reports TypeScript or syntax errors, inspect the exact error and fix `src/config/property.ts` until the production build passes cleanly.

## 7. Commit & Optional Deployment

```bash
cd "$TARGET_DIR"
git add -A
git commit -m "Initialize ${PROPERTY_NAME} PMS from Building OS template"
```

Ask the user before running remote commands. When confirmed, offer:
- Create repository: `gh repo create <owner>/${SLUG}-pms --private --source=.`
- Push: `git push -u origin main`
- Deploy to Vercel: `vercel --prod`

## 8. Summary Output

Print a clear summary:

```text
Building OS instance created for: ${PROPERTY_NAME}
Location: ${CITY}, ${STATE}
Structure: ${FLOORS} floors, ${UNITS} units
Directory: ${TARGET_DIR}

Next steps:
1. Preview locally: cd ${TARGET_DIR} && npm run dev (open /pms/dashboard)
2. Connect Supabase: add keys to .env.local and run `npx supabase db push`
3. Review local event multipliers in src/config/property.ts
4. Deploy: vercel --prod
```
