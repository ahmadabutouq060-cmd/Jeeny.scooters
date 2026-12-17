# Jeeny TerrainFit

Jeeny TerrainFit is a team-built campus scooter mobility project prepared for a Jeeny competition. The team placed in the top 9 among 250 teams.

The repository contains the Expo mobile application, supporting API and workspace packages, and the eight-slide competition pitch source in `artifacts/terrainfit-pitch`.

## Mobile app

- Expo, React Native, and TypeScript
- Rider-focused campus route matching and local trip simulation
- Terrain and vehicle suitability checks

## Pitch

The pitch source is in `artifacts/terrainfit-pitch`. It can be previewed from the workspace at `/terrainfit-pitch/`.

## Run

This is a pnpm workspace using Node.js 24. Install dependencies with `pnpm install`, then run workspace type checks with `pnpm run typecheck`. Mobile and pitch commands are defined in their package manifests.

## Scope

This is a competition prototype. Route terrain and vehicle checks are modeled, and booking, wallet, and trip behavior are local simulations. It does not connect to Jeeny's live fleet, dispatch, payments, or production systems.
