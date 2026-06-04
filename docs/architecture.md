# Misim Control Architecture

Status: foundation draft

## Intent

Misim Control should be built as a product with 3 major layers:

1. Runtime layer
2. Event and state normalization layer
3. App experience layer

The product should not become a thin skin hard-coupled to OpenClaw internals.
It should begin OpenClaw-first, but with a clean boundary for future runtime adapters.

## Layer 1: Runtime layer

Initial runtime:
- OpenClaw

Future possible runtimes:
- another OpenClaw deployment
- Odysseus
- custom agent runtimes
- mixed systems

Responsibilities of the runtime layer:
- perform actual task execution
- maintain sessions/agents/subagents
- manage tool access
- emit or expose health, scheduling, and task state

## Layer 2: Event and state layer

This is the heart of Misim Control.

Responsibilities:
- ingest raw runtime data
- normalize entities
- store lightweight persistent state for the product
- maintain artifact and notification indexes
- power desk, chat, office, and control panels

Normalized entity families:
- agents
- sessions
- tasks
- artifacts
- notifications
- schedules
- health
- deliveries

## Layer 3: App experience layer

Client stack:
- Flutter app shell
- Flame scene embedded for office simulation layer

Primary surfaces:
- Craw manager chat
- secondary agent access panel
- desk/inbox
- office top-down scene
- operations panels
- settings and environment info

## Recommended deployment structure

### Local/direct mode
- app may talk directly to a local Misim backend
- backend talks to local OpenClaw runtime
- best support for same-machine or same-LAN use

### Remote/server mode
- app talks to Misim backend over network
- backend talks to OpenClaw runtime locally/remotely
- best support for phone and external device use

### Cache/read-only fallback mode
- app shows last known state and selected artifacts
- no live control guarantees

## Why a separate backend is recommended

A separate backend makes it easier to:
- decouple UI from runtime quirks
- normalize multiple runtimes later
- handle authentication and synchronization cleanly
- implement durable notification and artifact pipelines
- avoid pushing too much orchestration logic into the client

## Early technical modules

### Flutter client
- app navigation shell
- side panels
- desk view
- manager chat
- secondary agent inspector/chat
- logs and monitoring views

### Flame office module
- top-down office map
- agent movement
- state animations
- desk delivery movement
- ambient office behavior

### Misim backend
- adapter host
- state store
- event ingestion
- artifact index
- notification pipeline
- health aggregation

### OpenClaw adapter
- sessions state sync
- subagent state sync
- cron/heartbeat visibility
- gateway health visibility
- task and artifact event normalization

## Non-goals for foundation phase

- no forced full multi-runtime abstraction before OpenClaw works well
- no uncontrolled social simulation
- no overbuilt distributed system before basic control flows are solid
