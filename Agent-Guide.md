<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Agent Guide

Agents must protect active background work and never enable automatic sleep without verification.

## Safe Onboarding Rules

- Start with automatic shutdown disabled (`idle.after_seconds` high or `stop` disabled) during initial checks.
- Inventory every route, scheduled job, background worker, and client.
- If an unattended caller cannot tolerate the 503 wake page, keep the service awake.
- Run `python -m sleepi.activity --assess assessment.json` to record verified onboarding checks.

## Reading JSON Contracts

- **`sleepi --check`:** Returns one JSON object per service with `decision` (`defer` or `conditional`), `idle_seconds`, and `probe_error`.
- **`sleepi status`:** Returns a JSON array with current state, decision reasons, and monotonic timestamps (`ns`).
- **`exit 1`:** Indicates a missing configuration file, invalid JSON, or a failed required probe.
- Never parse human error prose to infer cancellation permission.
