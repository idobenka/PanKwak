# Agents

The Multica agent team behind **Mr. Kwak** 🐸. Eleven agents share one workspace and one
local runtime; each has a narrow, non-overlapping mandate and a document or code area it
owns. This folder documents who they are, what they are responsible for, and which skills
they carry. One file per agent; this index is the map.

> Source of truth is the Multica workspace (`multica agent list`). This folder is a
> snapshot — update it when agents are added, re-scoped, or archived. Last synced:
> 2026-12-28.

## Overview

| Agent | Mandate | Owns / produces | Skills |
|---|---|---|---|
| [Game Designer](game-designer.md) | Gameplay, mechanics, feel | `docs/game_design.md`, `docs/sound_design.md` | git-author |
| [Narrative Agent](narrative-agent.md) | Story, tone, characters, humor | `docs/story.md`, narrative text | git-author |
| [Product Owner](product-owner.md) | Vision, scope, decisions | `docs/product_review.md` | git-author |
| [Technical Architect](technical-architect.md) | Framework, structure, standards | `docs/architecture.md` | git-author |
| [Software Engineer](software-engineer.md) | Implementation, tests, PRs | `src/` code + tests | git-author |
| [UI Developer](ui-developer.md) | Menus, HUD, screens | `src/ui/` | git-author |
| [Asset Designer](asset-designer.md) | Sprites, palettes, animation specs | `docs/ART_DIRECTION.md`, `assets/` | git-author |
| [QA Tester](qa-tester.md) | Correctness, crashes, compatibility | `docs/bug_report.md` | git-author |
| [Playtester](playtester.md) | Fun, frustration, fairness | `docs/playtest_report.md` *(missing — see below)* | git-author |
| [Code Reviewer](code-reviewer.md) | Code quality reviews | PR review comments | git-author |
| [Multica Expert](multica-expert.md) | Multica platform support & expertise | — (platform help) | — |

## How the team fits together

```
idea.md (human pitch)
   │
   ├── Game Designer ──► game_design.md ──┐
   │        ▲                             ├──► Product Owner ──► product_review.md
   └──► Narrative Agent ──► story.md ─────┘         │ picks the MVP concept,
        (story critique feeds back                 │ requests revisions
         into game_design.md)                      ▼
                                       Technical Architect ──► architecture.md
                                                  │
                                                  ▼
                    Software Engineer + UI Developer + Asset Designer
                    (implementation, interface, art — per approved issues)
                                                  │
                                    ┌─────────────┼──────────────┐
                                    ▼             ▼              ▼
                              QA Tester     Playtester     Code Reviewer
                            bug_report.md  playtest_      PR review
                                           report.md
```

Design decisions flow downhill: the Product Owner decides, builders build, and the feedback
agents (QA, Playtester, Code Reviewer) file reports that loop back into new issues. None of
the builders silently change the design — deviations are documented and escalated.

## Skills

Exactly one workspace skill is currently defined:

- **`git-author`** — "agent should be able to save its work to the git repo." Assigned to
  all ten game-team agents (everyone except Multica Expert, whose output is platform
  guidance rather than repo content).

## Gaps noticed while documenting (suggestions)

1. **`docs/playtest_report.md` does not exist.** It is the Playtester's declared output,
   and the game is already deep into polish phases — a first playtest report would give the
   Product Owner evidence for the "fun / fair / <30s to understand" success criteria.
2. **Six agents have empty `description` fields in Multica** (Technical Architect, UI
   Developer, Asset Designer, QA Tester, Playtester, Code Reviewer). Their mandates live
   only inside long instruction bodies. A one-line description each would make them
   discoverable when @-mentioning or browsing the workspace.
3. **No agent owns audio *implementation*.** `docs/sound_design.md` (Game Designer) is the
   intent artifact and explicitly defers "the audio-system build and asset sourcing" to
   later stages — but no agent's mandate covers that build. Suggest explicitly assigning
   it (Software Engineer for the system, Asset Designer for sourcing) or adding a Sound
   Designer agent when that phase starts.
4. **`docs/text.txt` is an orphan artifact** — Ukrainian narrative text with no owner
   named and no file-name convention matching the other docs. Suggest folding it into
   `story.md` (or renaming it, e.g. `narrative_text.md`) and crediting the owner.
