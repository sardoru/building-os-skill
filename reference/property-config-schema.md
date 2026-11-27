# `src/config/property.ts` Schema Reference

Every Building OS PMS instance derives its entire identity, building structure, pricing engine, local event multipliers, kiosk rules, legal copy, and seed data from a single typed file: `src/config/property.ts`.

To deploy Building OS for a new property, the Claude Code skill edits **only** the `export const property: PropertyConfig = { ... }` export while preserving all TypeScript interfaces.

## Core TypeScript Interfaces

```ts
export type UnitMode = "str" | "ltr" | "wtw" | "rehab";

export interface FloorConfig {
  number: number;
  label: string;
  type: "residential" | "commercial" | "parking" | "amenity";
  defaultMode: UnitMode;
  unitsPerFloor: number;
  customUnits?: SpecialUnitConfig[];
}

export interface SpecialUnitConfig {
  unitNumber: string;
  bedrooms: number;
  bathrooms: number;
  sqft: number;
  mode: UnitMode;
  isLoft?: boolean;
  spansFloors?: number[];
  isMerged?: boolean;
  mergedFrom?: string[];
  baseNightlyRate: number;
  baseMonthlyRent: number;
}

export interface BuildingRule {
  label: string;
  description: string;
  color: "red" | "amber" | "blue";
  severity: "info" | "warning" | "penalty";
  penaltyAmount?: number;
  fullWidth?: boolean;
}

export interface LocalEventConfig {
  name: string;
  startDate: string; // YYYY-MM-DD
  endDate: string;   // YYYY-MM-DD
  category: string;
  expectedDemand: "low" | "medium" | "high" | "very_high";
  rateMultiplier: number; // e.g. 1.35 for +35%
}
```

## Full `PropertyConfig` Contract

| Section | Fields | Notes |
|---------|--------|-------|
| **Identity** | `id`, `name`, `shortName`, `appName` | Fresh UUID for `id`; `appName` follows `${shortName}PMS` |
| **Location** | `address`, `city`, `state`, `stateCode`, `zip`, `timezone` | IANA timezone string (e.g. `America/Chicago`) |
| **Structure** | `totalFloors`, `totalUnits`, `floors[]`, `specialUnits[]` | Floors can mix `str`, `ltr`, `wtw`, and `rehab` dynamically |
| **Pricing** | `studioNightly` .. `fourBedMonthly`, `floorPremiumPerFloor`, `cleaningFee`, `taxRate`, `platformFeeRate`, `managementFeePercent`, `lateFeePercent`, `lateFeeGraceDays` | `floorPremiumPerFloor` defaults to `$5/night` per floor above base |
| **Operations** | `checkInTime`, `checkOutTime`, `rentDueDay`, `quietHoursStart`, `quietHoursEnd` | Defaults: `15:00` check-in, `11:00` check-out, rent due day `1` |
| **Rules** | `rules: BuildingRule[]` | Displayed on `/kiosk` during guest e-signature check-in |
| **Events** | `events: LocalEventConfig[]` | 8-12 researched local city events driving dynamic rate multipliers |
| **Legal** | `ownerEntity`, `managementEntity`, `evictionStatute`, `stateLaw` | Injected into generated PDF leases, addendums, and late notices |
| **Branding** | `primaryColor`, `metadataBaseUrl`, `description` | Hex brand color and deployment base URL |
| **Local** | `areaCode`, `employers[]`, `contractors[]`, `complianceVendors` | Grounds deterministic mock data and maintenance vendor lists |

## Default Pricing Baseline

When the operator does not supply custom rates during Round 2, the skill scales from these defaults:

| Unit Tier | Default Nightly (STR) | Default Monthly (LTR) |
|-----------|-----------------------|-----------------------|
| Studio | $89 / night | $1,100 / month |
| 1 Bedroom | $119 / night | $1,400 / month |
| 2 Bedroom | $159 / night | $1,900 / month |
| 3 Bedroom | $219 / night | $2,400 / month |
| 4 Bedroom | $350 / night | $4,500 / month |

- Floor elevation premium: `+$5 / night` per floor above base
- Cleaning fee: `$85`
- Tax rate: `9.75%`
- Platform fee: `3%`
- Management fee: `25%`
- Late fee: `10%` after `5` grace days
