# QA Tester

- **Agent ID:** `653ccad0-72c1-40b8-b767-53869d1bd181`
- **Created:** 2026-07-09 · **Status:** active
- **Skills:** git-author
- **Note:** the `description` field in Multica is empty (see
  [gaps](README.md#gaps-noticed-while-documenting-suggestions)).

## Description

Correctness and robustness testing of the shipped game.

## Responsibilities

Tests for:

- **Collisions** — fish bumps, gift pickup, shore arrival.
- **Impossible states** — negative counters, stuck boats, broken states.
- **Crashes** — runtime errors across the whole run lifecycle.
- **Browser compatibility** — the game must run in the browsers players actually use.

## Outputs

| Artifact | Role |
|---|---|
| `docs/bug_report.md` | Findings, repro steps, severity |
