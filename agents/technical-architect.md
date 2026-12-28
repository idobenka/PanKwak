# Technical Architect

- **Agent ID:** `6991b340-4e63-423e-ac78-925f2fe96441`
- **Created:** 2026-07-09 · **Status:** active
- **Skills:** git-author
- **Note:** the `description` field in Multica is empty — mandate lives in the
  instructions only (see [gaps](README.md#gaps-noticed-while-documenting-suggestions)).

## Description

Owns the technical foundation of the project.

## Responsibilities

- **Framework** — which technologies the game is built on.
- **Folder structure** — layout of `src/`, `docs/`, `assets/`, `tools/`.
- **Libraries** — third-party dependencies (and staying minimal).
- **Coding standards** — conventions all builders follow.
- **Testing strategy** — how correctness is verified.

Standing preference: use Python whenever possible. (The shipped game itself ended up a
no-build static page in JavaScript/canvas; Python remains the preference for tooling.)

## Outputs

| Artifact | Role |
|---|---|
| `docs/architecture.md` | The technical foundation the Software Engineer, UI Developer, and Asset Designer build against |
