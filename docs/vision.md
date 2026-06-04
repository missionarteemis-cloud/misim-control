# Misim Control v1 Spec

Status: draft v1
Owner vision: Diego + Craw
Primary runtime target: OpenClaw
Future target: multi-runtime agent operations cockpit

## 1. Executive summary

Misim Control is a mission-control and office-sim hybrid for managing agentic work.

Its purpose is not to replace OpenClaw's runtime. Its purpose is to make agentic work:
- visible
- reliable
- controllable
- persistent beyond chat
- pleasant to inhabit

Misim Control should begin as an OpenClaw-first control surface, then evolve into a runtime-agnostic control plane that can connect to other agent systems through adapters.

Core identity:
- Mission Control first
- Office sim second, but meaningful
- Chat with Craw manager as the primary interaction path
- Specialist agents visible and accessible behind secondary panels
- Results and artifacts delivered to a persistent in-app desk until explicitly archived or deleted

Primary platforms:
1. macOS
2. iOS
3. Android
4. Windows
5. Web only as development/LAN test target

Primary tech direction:
- Flutter for app shell and productivity UI
- Flame for the top-down office layer and agent animation layer

Recommended visual baseline:
- pixel / retro but elegant
- tile base: 24x24
- expandable side panels, cards, notifications, and inspector panes

## 2. Problem statement

OpenClaw is strong as a runtime and orchestration substrate, but the current working UX has real operational weaknesses:

- sub-agent completion and result delivery can be missed
- notifications depend too much on active chat sessions
- cron jobs and heartbeats are powerful but not sufficiently legible as a user-facing system
- context overflow in one session can damage unrelated user-facing notification flows
- artifacts and outputs do not have a durable, obvious home outside chat
- the user cannot easily observe agent state, queue state, delivery state, or runtime health in one place
- delegation is available but not yet ergonomically rewarding

Misim Control exists to solve these problems at the UX and control-plane layer.

## 3. Product goals

### 3.1 Functional goals
- Provide a reliable control surface for OpenClaw runtime state
- Provide a durable inbox/desk for agent outputs and notifications
- Decouple artifacts and important notifications from fragile chat/session context
- Visualize agent roles, state, and work progression in real time
- Expose logs, gateway health, session state, cron jobs, and heartbeat activity in a human-readable way
- Allow direct chat with Craw manager and secondary chat access to specialist agents
- Support local-first operation and remote use from phone/desktop

### 3.2 Experience goals
- Feel alive without becoming noisy or wasteful
- Make the office layer meaningful, not decorative theater
- Preserve clarity under load
- Reward delegation by making work visible and recoverable
- Make results impossible to "lose in the scroll"

### 3.3 Long-term goals
- Support multiple agent runtimes through adapters
- Become a reusable agent operations cockpit, not just an OpenClaw skin
- Evolve into a strong AI-native productivity product with a unique identity

## 4. Product principles

1. Runtime first, theater second
   - the office layer must reflect real state whenever possible

2. Chat is important but not canonical for delivery
   - artifacts, notifications, and work state must live outside chat too

3. Manager-first interaction model
   - user speaks primarily to Craw manager
   - specialist agents are available but secondary

4. Delegation should be selective, not bureaucratic
   - do not force multi-agent routing when single-agent execution is best

5. Ambient life is allowed, but must be controlled
   - social behavior should not create cost or noise without purpose

6. Offline is a mode matrix, not a boolean
   - design for several connectivity scenarios explicitly

## 5. High-level product structure

Misim Control should be designed as 3 logical layers:

### 5.1 Runtime layer
The system that performs real work.
Initially:
- OpenClaw

Later possible:
- another OpenClaw instance
- Odysseus
- a custom runtime
- mixed systems

### 5.2 Event and state layer
A normalized internal model of what is happening.
This layer converts runtime facts into stable concepts such as:
- agents
- sessions
- tasks
- artifacts
- deliveries
- notifications
- health events
- schedules
- heartbeat actions

### 5.3 Misim Control app layer
The user-facing experience:
- chat
- desk
- office map
- side panels
- inspector panes
- logs
- notifications center
- agent cards
- control actions

## 6. Interaction model

### 6.1 Primary interaction
Primary chat is with Craw manager.

Manager responsibilities:
- decide whether to do the work directly
- decide whether to wake or assign a specialist
- decide whether to split into subtasks
- decide whether to request peer review or consultation
- decide whether to keep specialists dormant

### 6.2 Secondary interaction
The user can also talk to specialist agents through a secondary panel.

This should not replace the manager-first flow.
It exists for:
- direct inspection
- manual steering
- targeted corrections
- specialist conversations when desired

### 6.3 Agent role cast for v1
Persistent visible cast:
- Craw manager
- coder
- researcher
- ops
- designer
- writer/docs

These agents are conceptual roles first.
Their underlying runtime implementation can start simpler than the full visual fiction.

## 7. Agent operating model

### 7.1 Current reality
Today, Craw often works directly and only delegates when needed.
This is not a flaw.

### 7.2 Future with Misim Control
Misim Control should not force unnecessary partitioning.
Instead, it should make delegation more usable, visible, and safe.

Correct model:
- manager-first
- selective delegation
- persistent specialists when useful
- ephemeral workers for task spikes

### 7.3 Agent states
Recommended core visible states:
- dormant
- idle
- active
- blocked
- cooldown
- refresh-needed
- offline

Optional visual flavor states:
- at desk
- in lounge
- delivering artifact
- in review
- in maintenance

### 7.4 Dormant agents
Dormant agents are not failures. They are healthy inactive specialists.

Visual office behavior:
- they may be sleeping, absent, dimmed, or off-shift
- they can re-enter the office when invoked

### 7.5 Idle agents and ambient behavior
Idle specialists may:
- remain at their desk
- move to a lounge or break area
- perform lightweight ambient behavior
- occasionally exchange short spontaneous lines

This should be event-driven and constrained.

## 8. Spontaneous agent life model

The office should feel alive, but life must be controlled.

### 8.1 Allowed life layers

#### Layer A: non-LLM ambient behavior
Implemented with code, state machines, and weighted rules.
Examples:
- walking to lounge
- returning to desk
- placing a plant, mug, or board item
- carrying an artifact to the user desk
- looking busy or cooling down after a task

This should not use the primary model.

#### Layer B: micro-social generative behavior
Implemented with templates or cheap/local models.
Examples:
- a short relevant comment about a completed task
- a lightweight spontaneous exchange between idle agents
- a reflective line about the office state
- a small environmental change proposal

This should be low-frequency and low-cost.

#### Layer C: real agent-to-agent work dialogue
Reserved for meaningful cases:
- handoff
- review
- disagreement
- clarification
- planning

This may use the primary model when truly justified.
It must never become uncontrolled constant chatter.

### 8.2 Design rule
No free open-ended social simulation by default.
Conversation should be:
- useful
- constrained
- sparse
- grounded in office/runtime state

## 9. Desk / inbox / artifact surface

This is one of the core product primitives.

### 9.1 Purpose
Provide a persistent place where the user receives:
- documents
- images
- screenshots
- PDFs
- reports
- logs snapshots
- task summaries
- review requests
- blockers
- generated assets

### 9.2 Behavior
Artifacts remain on the desk until the user:
- archives them
- deletes them
- files them elsewhere
- marks them resolved

### 9.3 Required metadata for each item
- id
- title
- type
- producer agent
- task id
- created at
- preview thumbnail if possible
- source runtime
- state: unread / viewed / archived / deleted / needs-review
- delivery history
- optional tags

### 9.4 Notification styling direction
Notifications should be graphically meaningful:
- color-coded by class
- icon-coded by type
- potentially grouped by urgency or origin

Exact visual design can evolve later.

## 10. Why Misim Control improves delegation instead of harming it

A key concern is whether this system will force agent partitioning and reduce efficiency.

### 10.1 Bad version
Bad version:
- all work always split across many agents
- mandatory handoffs
- artificial chatter
- high orchestration tax

### 10.2 Good version
Good version:
- manager decides whether to work directly or delegate
- specialists wake only when useful
- delegation becomes more common only because it becomes easier and safer
- the office reflects actual work instead of inventing unnecessary ceremony

Conclusion:
A well-designed Misim Control should improve optimization, not damage it.

## 11. Context lifecycle and overflow handling

Each meaningful agent role should be treated as having:
- active context
- summarized memory
- long-term role memory
- task history
- artifact references
- refresh thresholds

### 11.1 Why this matters
The current runtime can suffer from context overflow or degraded sessions.
Misim Control should make this state visible and manageable.

### 11.2 Required system behavior
When an agent crosses a threshold:
- save task state
- save decisions
- save blockers
- save artifact pointers
- compact or summarize
- refresh or rotate session
- rehydrate with only relevant state

### 11.3 Office-sim metaphor
This can be represented visually as:
- going to the bathroom
- clearing desk clutter
- filing papers
- taking a maintenance break
- returning refreshed

This is only a metaphor on top of a real context-management mechanism.

## 12. Cron, heartbeat, and notification design

### 12.1 Current issue
Important messages currently risk depending on active conversation sessions.
That is fragile.

### 12.2 Required design correction
Notifications should not depend on a long-lived chat session as their only delivery path.

Instead, important scheduled and system outputs should use a dedicated notification pipeline:
- scheduler fires
- small payload generated
- stored in event/state layer
- delivered through notification worker
- marked as delivered or failed
- optionally mirrored into chat

### 12.3 Heartbeat meaning
Heartbeat should be treated as:
- periodic system wake
- maintenance and follow-up trigger
- completion sweep trigger
- status-check trigger

In Misim Control, heartbeat should become visible and inspectable:
- when it fired
- what it checked
- what it did
- whether it produced user-visible outcomes

### 12.4 Cron and heartbeat monitoring panel
Recommended panel contents:
- active jobs
- last run
- next run
- last result
- duplicate-trigger detection
- failure count
- dedupe state

## 13. Connectivity and offline model

Offline is not a single case. It is a matrix.

### 13.1 Case matrix

#### Case A: local app + local runtime + no internet
Should work if:
- runtime is on the same machine
- required models are local or local fallbacks exist
- required tools do not need WAN access

#### Case B: external device + same LAN + no WAN internet
Should work if:
- backend/runtime are reachable on local network
- security posture allows LAN access

#### Case C: external device offline, backend elsewhere
No live operation, only local cached state if implemented.

#### Case D: external device online, backend host offline
No live operation, unless there is still a reachable local path such as VPN/LAN/Tailscale.

### 13.2 Product recommendation
Build one product with multiple modes, not two separate apps.

Recommended modes:
- local/direct mode
- remote/server mode
- cache/read-only fallback mode

## 14. Technical architecture recommendation

### 14.1 Client
Flutter app
Responsibilities:
- navigation shell
- panels and cards
- chat UI
- desk UI
- notifications center
- settings
- logs view
- office scene host

### 14.2 Simulation/UI scene layer
Flame inside Flutter
Responsibilities:
- top-down office
- movement
- state animations
- delivery animations
- ambience
- office map interaction

### 14.3 Misim backend
Separate backend service recommended.
Responsibilities:
- auth
- event ingestion
- state normalization
- artifact index and storage references
- notification pipeline
- runtime adapters
- connectivity mode handling

### 14.4 OpenClaw adapter
Initial runtime adapter.
Responsibilities:
- session and agent state ingestion
- cron/heartbeat ingestion
- logs and health access
- artifact creation hooks or wrappers
- control actions: steer, wake, inspect, retry, archive

### 14.5 Future adapters
Long-term adapter interface should support:
- Odysseus
- custom runtimes
- mixed multi-runtime setups

## 15. Runtime adapter model

A runtime adapter should normalize these concepts:

### 15.1 Agents
- id
- role
- state
- capabilities
- current task
- session reference
- health markers

### 15.2 Tasks
- id
- title
- origin
- owner agent
- priority
- state
- start time
- end time
- blockers
- outputs

### 15.3 Artifacts
- id
- type
- URI/path
- preview
- producer
- task reference
- created at
- delivery state

### 15.4 Notifications
- id
- title
- body
- severity
- source
- delivery targets
- delivery result

### 15.5 Schedules
- id
- type: cron/heartbeat/reminder
- cadence
- last run
- next run
- last outcome

### 15.6 Health
- gateway status
- runtime status
- session pressure
- queue depth
- stale tasks
- last adapter sync

## 16. Office spatial system

A spatial system should be defined early.

### 16.1 Baseline grid
- tile base: 24x24

### 16.2 Why define this early
It improves:
- legibility
- movement rules
- scalable map design
- consistent asset production
- placement of labels and speech bubbles
- desk and room semantics

### 16.3 Early spatial entities
- manager desk
- coder desk
- researcher desk
- ops desk
- designer desk
- writer/docs desk
- user desk / inbox desk
- lounge / break area
- review area
- archive/storage area
- gateway/server/maintenance area (optional visual metaphor)

### 16.4 Suggested metadata for assets and map objects
For sprites and environment objects, store metadata such as:
- id
- asset path
- tile size
- bounding box
- anchor point
- interaction zone
- animation states
- role tags
- collision flag
- z-layer

## 17. Graphics and asset pipeline

### 17.1 Design source tools
Recommended:
- Figma for UI, panels, cards, overlays, layout systems
- Aseprite for sprites, tiles, animations, pixel assets

### 17.2 Asset categories
- characters
- tilemaps
- office props
- desk objects
- notification icons
- panel icons
- environmental decorations
- speech bubble styles

### 17.3 Professional workflow recommendation
Three layers:

1. design source
   - figma files
   - aseprite files
   - concept images

2. production assets
   - sprite sheets
   - pngs
   - tilemaps
   - icon exports
   - palette tokens

3. runtime integration
   - organized assets directory
   - metadata definitions
   - animation mapping
   - scene references

### 17.4 Input modes Diego can provide
Useful accepted sources:
- Figma frames
- palette definitions
- sprite sheets
- single PNG assets
- office sketch images
- tilemap references
- component screenshots

These can be converted into Flutter/Flame runtime structures.

## 18. UI structure recommendation

### 18.1 Main office screen
Contains:
- top-down office view
- visible agent positions/states
- desk notifications surface
- ambient interactions

### 18.2 Primary chat panel
Chat with Craw manager.
This is the main command surface.

### 18.3 Secondary agent panel
Contains:
- direct chat access to specialist agents
- role descriptions
- status
- active task
- recent outputs

### 18.4 Desk panel
Contains:
- incoming artifacts
- unread items
- filters
- archive/delete actions
- preview cards

### 18.5 Operations panels
Expandable mission-control panels for:
- gateway health
- sessions
- logs
- cron
- heartbeat
- delivery state
- notification history

## 19. What should use code vs models

### 19.1 Code / algorithms / deterministic systems should handle
- office movement
- idle behavior
- zone routing
- desk deliveries
- panel state
- notification routing
- scheduling logic
- artifact persistence
- context threshold warnings
- compact/refresh workflows
- most ambience

### 19.2 Small or cheap models may handle
- micro-comments
- low-stakes summaries
- ambient social one-liners
- labeling or titling small things
- short reflective lines

### 19.3 Primary model should handle
- real task execution
- planning
- research
- coding
- serious summaries
- meaningful agent negotiation
- strategic decisions

## 20. Product scope for v1

### 20.1 Included in v1
- OpenClaw-first integration
- manager chat
- secondary agent panel
- desk/inbox
- gateway/session/health visibility
- cron and heartbeat visibility
- artifacts persistence
- basic office scene with role desks and visible states
- remote and local mode planning
- foundational context lifecycle model

### 20.2 Limited in v1
- only modest ambient spontaneity
- no uncontrolled constant inter-agent chatter
- no full multi-runtime support yet
- web target only for testing/LAN preview

### 20.3 Deferred beyond v1
- polished multi-runtime ecosystem
- richer social simulation
- more advanced office customization
- full plugin adapter SDK

## 21. Suggested phased roadmap

### Phase 0: Foundation spec and runtime event model
Goals:
- define normalized entities
- define adapter contract
- define artifact lifecycle
- define notification pipeline
- define offline/connectivity matrix
- define office map baseline and tile rules

Outputs:
- architecture docs
- event schema
- entity schema
- integration assumptions

### Phase 1: Functional Mission Control
Goals:
- build app shell in Flutter
- build backend/service layer for Misim Control
- implement OpenClaw adapter
- implement manager chat
- implement desk/inbox
- implement status panels
- implement notification pipeline and persistence

Outputs:
- useful control tool even before rich office sim

### Phase 2: Office Layer v1
Goals:
- integrate Flame office view
- build role desks and room zones
- add visible agent states
- add simple movement and state transitions
- add desk delivery animation
- add basic ambient idling

Outputs:
- office becomes operationally meaningful

### Phase 3: Context lifecycle and agent refresh
Goals:
- surface session pressure
- implement agent refresh workflow visibility
- visual metaphors for compaction/maintenance
- make stale or overflow risk visible before failure

Outputs:
- office helps prevent runtime degradation

### Phase 4: Ambient life and social layer
Goals:
- add controlled micro-social behavior
- add environmental changes and office personalization
- add optional reflective or contextual banter

Outputs:
- office feels alive without becoming noisy

### Phase 5: Generalized adapter layer
Goals:
- formalize generic adapter contract
- test another runtime integration
- separate runtime-specific assumptions from product core

Outputs:
- Misim Control becomes a platform, not just an OpenClaw companion

## 22. Flow diagrams

### 22.1 High-level system flow

```text
User
  |
  v
Misim Control App (Flutter + Flame)
  |
  v
Misim Backend / State Layer
  |            |             |
  |            |             +--> Notification Pipeline
  |            +----------------> Artifact Store / Desk Index
  +-----------------------------> Runtime Adapter (OpenClaw first)
                                   |
                                   v
                               OpenClaw Runtime
                                   |
                +------------------+------------------+
                |                  |                  |
                v                  v                  v
             Sessions           Cron/Heartbeat      Agents/Subagents
                |                  |                  |
                +------------------+------------------+
                                   |
                                   v
                               Events / Results
                                   |
                                   v
                      Normalized Tasks / Artifacts / Health
                                   |
                                   v
                        Desk / Office / Chat / Notifications
```

### 22.2 Work execution flow

```text
User asks Craw manager
        |
        v
Manager decides:
  - do directly
  - wake specialist
  - split task
  - request consultation
        |
        v
Runtime executes work
        |
        +--> task state updates
        +--> logs
        +--> artifacts
        +--> notifications
        +--> health/session pressure
        |
        v
Misim backend normalizes outcomes
        |
        +--> desk item created
        +--> office state updated
        +--> notification delivered
        +--> chat summary optionally shown
        |
        v
User sees result in desk and office, even if chat scroll is missed
```

### 22.3 Context refresh flow

```text
Agent session accumulates context
        |
        v
Threshold monitor detects pressure
        |
        v
Persist essentials:
  - task state
  - decisions
  - blockers
  - artifact refs
  - short summary
        |
        v
Refresh / compact / rotate session
        |
        v
Rehydrate agent with lean context
        |
        v
Agent returns to visible working or idle state
```

### 22.4 Connectivity mode matrix

```text
Mode 1: Local direct
App and runtime same machine or LAN
-> highest offline potential

Mode 2: Remote server
App talks to backend over network
-> best for phone/remote use

Mode 3: Cached fallback
No live backend/runtime path
-> read-only cached state, limited actions
```

## 23. Risks

### Product risks
- over-investing in simulation before solving operational reliability
- building too much runtime-specific behavior into product core
- making the office cute but not useful
- creating too much social noise

### Technical risks
- weak event normalization
- artifact persistence not guaranteed
- notification pipeline still coupled to chat
- multi-platform complexity too early
- local/remote mode confusion if not modeled explicitly

### UX risks
- too many panels too early
- unclear state semantics
- office clutter reducing readability
- overuse of specialist agents due to aesthetic temptation

## 24. Recommendations for next steps

Immediate next steps:
1. turn this document into a tracked project spec
2. define normalized entity schemas
3. define OpenClaw adapter requirements
4. define desk item lifecycle
5. define notification pipeline separate from chat sessions
6. define office spatial prototype using 24x24 grid
7. define initial agent role card schema
8. produce first low-fidelity layout sketches in Figma

## 25. Open questions for next iteration

- exact auth model for remote use
- artifact storage strategy and retention rules
- whether Misim backend should be embedded in local mode or always separate
- exact extent of direct agent chat access in v1
- whether office customization is user-driven, agent-driven, or both
- how much of heartbeat internals to expose to users versus summarize

## 26. Final recommendation

Build Misim Control as:
- one product
- one app client
- one concept of state
- multiple connectivity modes
- OpenClaw-first
- adapter-ready

Start by making it operationally indispensable.
Then make it feel alive.

That order is the difference between a toy and a system.