# Misim Control

Misim Control is an OpenClaw-first mission control and office-sim hybrid for managing agentic work.

It starts as a control surface for Craw and the OpenClaw runtime, then evolves into a runtime-agnostic cockpit for other agent systems.

## Vision

Misim Control exists to make agentic work:
- visible
- reliable
- controllable
- persistent beyond chat
- pleasant to inhabit

Core identity:
- Mission Control first
- Office sim second, but meaningful
- Chat with Craw manager as the main interaction path
- Specialist agents visible and accessible through secondary panels
- Persistent in-app desk/inbox for results and artifacts

## Primary targets

- macOS
- iOS
- Android
- Windows
- Web only as a development/LAN preview target

## Planned stack

- Flutter for app shell and mission-control UI
- Flame for top-down office simulation layer
- OpenClaw adapter as first runtime integration

## Current status

Early foundation phase.

Initial goals:
- define product and technical architecture
- define normalized runtime entities
- define desk/artifact lifecycle
- define notification pipeline separate from chat fragility
- scaffold app and backend structure
- prepare OpenClaw-first integration

## Repository structure

```text
app/                  Flutter client
backend/              Misim backend and adapter services
packages/             Shared packages/modules
assets/               Sprites, tilemaps, palettes, UI assets
scripts/              Dev and build helpers
docs/                 Product, architecture, roadmap, schemas
```

## Working principles

1. Runtime first, theater second
2. Manager-first UX
3. Artifacts must survive beyond chat
4. Ambient life should be controlled, sparse, and meaningful
5. OpenClaw first, adapter-ready for future runtimes

## Related docs

- `docs/vision.md`
- `docs/architecture.md`
- `docs/runtime-adapter-model.md`
- `docs/office-sim-model.md`
- `docs/connectivity-modes.md`
- `docs/roadmap.md`
- `docs/task-breakdown-phase-1.md`
