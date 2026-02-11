# Idle Asteroid Miner

An idle/incremental browser game about managing automated mining operations across asteroid fields — built with Angular and packaged as a mobile app via Capacitor.

## Game Concept

You oversee a growing fleet of automated mining drones sent to harvest resources from different asteroid fields in the belt. Resources accumulate passively, fund upgrades and new miners, and eventually you can prestige — resetting your run in exchange for permanent multipliers that make each future run faster and more powerful.

## Tech Stack

| Tool | Purpose |
|------|---------|
| **Angular** | Frontend framework (component architecture, TypeScript, reactive state) |
| **Capacitor** | Compiles the web app to native iOS & Android apps |
| **localStorage** | Save system (auto-save + export/import) |

## Core Gameplay Loop

1. Assign miners to asteroid fields
2. Resources accumulate over time
3. Spend resources on better miners and upgrades
4. Unlock new field types as you progress
5. Prestige for permanent Stardust bonuses, then repeat faster

## Asteroid Field Types

| Field | Primary Resource | Secondary | Unlock |
|-------|-----------------|-----------|--------|
| **Rocky** | Stone / Iron Ore | Silica | Starting field |
| **Icy** | Ice / Water | Rare Gases | Mid-game |
| **Metallic** | Titanium / Nickel | Platinum | Late-game |

## Getting Started (Development)

```bash
npm install
ng serve          # Development server at http://localhost:4200

# Mobile builds
npx cap add android
npx cap add ios
npx cap sync
npx cap open android   # Opens Android Studio
npx cap open ios       # Opens Xcode
```

## Project Structure

```
src/
├── app/
│   ├── core/           # Tick loop, save/load, game state
│   ├── models/         # TypeScript interfaces (Resource, Miner, Upgrade, Field)
│   ├── services/       # GameService, SaveService, PrestigeService
│   └── components/     # UI panels
└── assets/
    └── data/           # JSON config files for game data
```

## Design Document

See [DESIGN.md](./DESIGN.md) for the full technical design spec, data models, and implementation roadmap.
