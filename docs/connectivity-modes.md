# Connectivity Modes

Status: draft

## Principle

Offline is not a binary feature. Misim Control should model multiple connectivity scenarios explicitly.

## Mode A: local direct

Characteristics:
- app and backend/runtime on the same machine or same LAN
- best support for local-first and partial offline operation

Works best when:
- OpenClaw runtime is local
- fallback/local models exist
- required tools do not need internet

## Mode B: remote server

Characteristics:
- app connects to Misim backend over network
- best support for phone and remote management

Works best when:
- backend is reachable securely
- runtime health and state are mirrored through backend

## Mode C: cached fallback

Characteristics:
- no live control guarantee
- read-only or limited interaction mode
- useful for viewing last-known state, selected artifacts, and previous events

## Example cases to support

1. Same machine, no internet
2. Same LAN, no WAN internet
3. Device offline, backend elsewhere
4. Device online, backend host offline

## Product recommendation

Build one product with multiple modes, not multiple separate apps in v1.
