# Office Sim Model

Status: draft

## Purpose

The office sim layer should visualize real work and state as much as possible.
It should not become decorative theater disconnected from runtime truth.

## Core office cast

Persistent visible roles for v1:
- Craw manager
- coder
- researcher
- ops
- designer
- writer/docs

## Agent state model

Recommended visible states:
- dormant
- idle
- active
- blocked
- cooldown
- refresh-needed
- offline

## Spatial principles

Tile base:
- 24x24

Initial office zones:
- manager desk
- coder desk
- researcher desk
- ops desk
- designer desk
- writer/docs desk
- user desk / inbox desk
- lounge area
- review area
- archive/storage area

## Behavior layers

### Layer A: deterministic ambient behavior
No primary model needed.
Examples:
- walk to lounge
- return to desk
- carry output to desk
- idle animation
- maintenance behavior

### Layer B: controlled micro-social behavior
Can be template-driven or use low-cost models.
Examples:
- brief comments
- short exchanges
- minor office decoration updates

### Layer C: real work dialogue
Reserved for meaningful handoff/review/planning.
Should be constrained and sparse.

## Desk delivery metaphor

When a task produces a user-visible output:
- artifact entry is created in state layer
- office sim may animate delivery to user desk
- desk retains the item until archived or deleted

## Context refresh metaphor

If an agent needs session compaction/refresh:
- visual metaphor may show maintenance or bathroom break
- underlying system must actually preserve and rehydrate task state
