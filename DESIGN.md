# Idle Asteroid Miner — Technical Design Document

> This document is intended for AI models and developers implementing the game. It defines the architecture, data models, systems, and phased roadmap.

---

## Architecture Overview

The game is a **single-page Angular application** wrapped with **Capacitor** for mobile deployment. There is no backend — all state is managed client-side and persisted to `localStorage`.

**Key design principles:**
- All game data (field configs, miner tiers, upgrade trees) lives in JSON files under `src/assets/data/` — not hardcoded in TypeScript
- A central `GameService` owns the mutable `GameState` and exposes observables that components subscribe to
- The tick loop runs via `requestAnimationFrame` with delta-time calculations so the game works correctly at any frame rate
- Offline progress is calculated once on load by comparing saved timestamp to current time (capped at 8 hours)

---

## Data Models

### `Resource`
```typescript
interface Resource {
  id: string;           // e.g. "iron_ore", "ice", "titanium"
  name: string;
  amount: number;
  perSecond: number;    // calculated from active miners
}
```

### `AsteroidField`
```typescript
interface AsteroidField {
  id: string;           // "rocky" | "icy" | "metallic"
  name: string;
  unlocked: boolean;
  yields: { resourceId: string; baseRate: number }[];
  unlockCost?: { resourceId: string; amount: number }[];
}
```

### `Miner`
```typescript
interface Miner {
  id: string;
  name: string;
  tier: number;
  fieldId: string;      // which field type this miner works on
  baseCost: { resourceId: string; amount: number }[];
  baseOutput: { resourceId: string; rate: number }[];
  count: number;        // how many the player owns
  costScaling: number;  // multiplier per purchase (e.g. 1.15)
}
```

### `Upgrade`
```typescript
interface Upgrade {
  id: string;
  name: string;
  description: string;
  cost: { resourceId: string; amount: number }[];
  purchased: boolean;
  effect: UpgradeEffect;
}

interface UpgradeEffect {
  type: "miner_output" | "miner_cost" | "field_unlock" | "prestige_bonus";
  targetId?: string;    // miner id, field id, etc.
  multiplier?: number;
}
```

### `PrestigeUpgrade`
```typescript
interface PrestigeUpgrade {
  id: string;
  name: string;
  description: string;
  stardustCost: number;
  purchased: boolean;
  effect: UpgradeEffect;
}
```

### `GameState`
```typescript
interface GameState {
  resources: Record<string, Resource>;
  fields: Record<string, AsteroidField>;
  miners: Record<string, Miner>;
  upgrades: Record<string, Upgrade>;
  prestige: {
    count: number;
    stardust: number;
    totalStardustEarned: number;
    prestigeUpgrades: Record<string, PrestigeUpgrade>;
  };
  stats: {
    totalResourcesMined: Record<string, number>;
    timePlayed: number;       // seconds
    lastSaveTime: number;     // Unix timestamp ms
  };
}
```

---

## Services

### `GameService`
- Owns `GameState` as a reactive `BehaviorSubject<GameState>`
- Runs the main tick loop (delta-time based)
- Methods: `buyMiner(id)`, `buyUpgrade(id)`, `unlockField(id)`, `prestige()`
- Calculates `perSecond` rates for all resources each tick

### `SaveService`
- `save()`: serializes `GameState` to JSON → `localStorage`
- `load()`: deserializes from `localStorage`, calculates offline progress
- `exportSave()`: returns base64-encoded save string
- `importSave(str)`: decodes and loads a save string
- Auto-save triggered every 30 seconds and on Capacitor `appStateChange` (background)

### `PrestigeService`
- `canPrestige(): boolean` — checks if player meets prestige threshold
- `calculateStardustReward(): number` — based on total resources mined
- `doPrestige()` — resets game state, preserves prestige upgrades + stardust

### `ConfigService`
- Loads JSON config files from `assets/data/` on app init
- Provides field definitions, miner tiers, upgrade trees to other services

---

## Asteroid Fields Detail

### Rocky Field (Starting)
- Resources: `iron_ore`, `stone`, `silica`
- Miners: Basic Drill → Rock Crusher → Autonomous Excavator
- Unlock: Free (starting field)

### Icy Field (Mid-game)
- Resources: `ice`, `water`, `rare_gas`
- Miners: Ice Pick Drone → Cryo Drill → Sublimation Array
- Unlock: Requires 500 iron_ore + 200 stone

### Metallic Field (Late-game)
- Resources: `titanium`, `nickel`, `platinum`
- Miners: Metal Claw → Plasma Cutter → Nano-Miner Swarm
- Unlock: Requires 1,000 water + 50 rare_gas

---

## Prestige System

**Threshold:** Player can prestige after mining a combined total of 1,000,000 resources (all types).

**Stardust Formula:**
```
stardust = floor(sqrt(totalResourcesMined / 1,000,000)) * 10
```
Minimum 10 Stardust per prestige.

**On Prestige:**
- Reset: all resources, miners, upgrades, field unlock status
- Keep: stardust balance, prestige upgrade purchases, prestige count, stats

**Prestige Upgrade Tree (examples):**
- "Better Drills" — all miner output +25% (costs 10 Stardust)
- "Bulk Buy" — unlock buy 10/100 buttons (costs 5 Stardust)
- "Head Start" — begin each run with Rocky field already at level 5 (costs 20 Stardust)
- "Platinum Rush" — Metallic field unlocked at game start (costs 50 Stardust)

---

## UI Component Structure

```
AppComponent
├── ResourcePanelComponent       # Top bar: current resources + per/sec rates
├── FieldsViewComponent          # Main area: tabs for each unlocked field
│   └── FieldCardComponent       # Per-field: miner list + buy buttons
├── UpgradeShopComponent         # Side panel: available upgrades
├── PrestigePanelComponent       # Prestige button + stardust upgrades
└── SettingsComponent            # Save/load/export/import, stats
```

---

## Number Formatting

Use a shared `NumberFormatPipe` that formats large numbers:
- < 1,000 → raw number ("523")
- 1K – 999K → "1.2K"
- 1M – 999M → "3.4M"
- 1B+ → "1.2B", "4.5T", etc.

---

## Save Format

Auto-save key: `idle_asteroid_miner_save`

Saved as: `JSON.stringify(gameState)` → `btoa()` (base64 encoded)

---

## Implementation Roadmap

| Phase | Deliverable | Key Files |
|-------|-------------|-----------|
| **1** | Angular + Capacitor scaffold | `package.json`, `angular.json`, `capacitor.config.ts` |
| **2** | Data models + JSON config files | `src/app/models/`, `src/assets/data/*.json` |
| **3** | `GameService` tick loop | `src/app/services/game.service.ts` |
| **4** | Rocky field + Basic Miner (first playable) | `FieldCardComponent`, `ResourcePanelComponent` |
| **5** | `SaveService` (save/load + offline progress) | `src/app/services/save.service.ts` |
| **6** | Icy + Metallic fields and their miners | Update JSON configs + field unlock logic |
| **7** | Upgrade shop | `UpgradeShopComponent`, `src/assets/data/upgrades.json` |
| **8** | Prestige system | `PrestigeService`, `PrestigePanelComponent` |
| **9** | UI polish (animations, formatting pipe, tooltips) | `NumberFormatPipe`, CSS transitions |
| **10** | Capacitor mobile build (Android first) | `android/`, Capacitor docs |

---

## Notes for Implementors

- Always drive game config from JSON files — never hardcode resource IDs or miner names directly in TypeScript. This makes balancing easy without code changes.
- The tick loop should use `deltaTime` in seconds. Resources per second × deltaTime = resources gained per tick.
- Miner cost scaling: `currentCost = baseCost * costScaling^count`. Pre-calculate "cost of next N miners" for bulk buy UI.
- Capacitor's `App.addListener('appStateChange', ...)` fires when the app goes to background — trigger `SaveService.save()` here.
- Test offline progress by manually setting `lastSaveTime` to an hour in the past in localStorage.
