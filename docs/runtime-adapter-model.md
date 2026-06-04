# Runtime Adapter Model

Status: draft

## Goal

Define the normalized contract between Misim Control and any underlying runtime.

OpenClaw is the first target, but the model should avoid unnecessary OpenClaw-specific leakage.

## Entity groups

### Agents
Fields to normalize:
- id
- displayName
- role
- state
- capabilities
- currentTaskId
- sessionId
- lastActivityAt
- healthFlags

### Sessions
Fields to normalize:
- id
- runtimeSessionKey
- linkedAgentId
- model
- status
- totalTokens
- contextTokens
- overflowRisk
- startedAt
- updatedAt

### Tasks
Fields to normalize:
- id
- title
- origin
- ownerAgentId
- state
- priority
- createdAt
- startedAt
- completedAt
- blockers
- artifactIds

### Artifacts
Fields to normalize:
- id
- type
- title
- sourceRuntime
- sourceTaskId
- producerAgentId
- uri
- previewUri
- createdAt
- deliveryState
- deskState

### Notifications
Fields to normalize:
- id
- kind
- severity
- title
- body
- sourceEntityType
- sourceEntityId
- createdAt
- deliveredAt
- failedAt
- retryCount

### Schedules
Fields to normalize:
- id
- kind
- displayName
- cadence
- enabled
- lastRunAt
- nextRunAt
- lastOutcome

### Health
Fields to normalize:
- gatewayStatus
- runtimeStatus
- staleAgents
- staleTasks
- sessionPressureWarnings
- adapterLastSyncAt

## OpenClaw-first mapping targets

OpenClaw-specific inputs likely include:
- sessions list/status
- subagents list/status
- cron jobs and runs
- heartbeat-related task outcomes
- gateway health/status
- artifacts produced by flows or tools

## Adapter responsibilities

Each adapter should:
1. fetch and normalize state
2. emit product-friendly event updates
3. expose safe control actions where supported
4. preserve references back to raw runtime identifiers

## Future design note

When the second runtime is integrated, this document should be hardened into a real contract and versioned.
