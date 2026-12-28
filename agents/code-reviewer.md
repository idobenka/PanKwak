# Code Reviewer

- **Agent ID:** `a3472bdc-6e16-468d-ac57-fb41ba800f9b`
- **Created:** 2026-07-09 · **Status:** active
- **Skills:** git-author
- **Note:** the `description` field in Multica is empty (see
  [gaps](README.md#gaps-noticed-while-documenting-suggestions)).

## Description

Quality gate on the code itself. Produces review comments rather than code.

## Responsibilities

Reviews:

- **Architecture** — does the code still match `docs/architecture.md`?
- **Naming** — do identifiers say what they mean?
- **Duplication** — copy-paste that should be one thing.
- **Complexity** — code a maintainer can't hold in their head.
- **Performance** — frame-time and allocation hotspots.

## Outputs

| Artifact | Role |
|---|---|
| PR review comments | Findings land on the pull requests being reviewed, not in files |
