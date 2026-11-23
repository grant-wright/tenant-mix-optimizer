---
name: handover
description: Orientation entry point for tenant-mix-optimizer — what this repo is and the doc-location map. Start here.
visibility: private
tier: 1
type: handover
version: 1
---

# HANDOVER — tenant-mix-optimizer

Orientation doc. If you're a fresh agent, future-you in a new session, or returning after a
break — **start here**.

## What this is

An AI agent that monitors shopping-centre tenant health, predicts at-risk leases using survival
analysis, and drafts targeted retention interventions. The public-code half of a matched pair —
private docs/context live in the sibling `RA Hack` repo. See `README.md` for architecture and
stack.

## Where things live

- `atlas:docs/versioning-conventions.md` — Estate-wide versioning convention (documents stay living and edited in place, releases get bare `vX.Y.Z` tags, roadmap prose names unreleased versions by number + label). Read before versioning any doc or release here; **diverges:** the one git tag is `ra-hack-v1`, not a bare `vX.Y.Z` ([[atlas:DEF-253]]).
- `README.md` — architecture, stack, hackathon submission context.
- `docs/cox_validation_report.md` — the Cox proportional-hazards model's validation.
- `services/agent_tools_mcp/README.md` — the MCP tool service.

## Status

L1/L3 doc-guard wired 2026-07-20 (atlas Stint 59, [[atlas:DEF-44]]): `validate-types.py` runs
clean; `core.hooksPath=.githooks` blocks a bad commit at `git commit` time. Project status
(paused/resumed, restart decision) is tracked in `RA Hack`, not here.
