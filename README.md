# Mr. Kwak 🐸 — a game built by an AI agent team

A small, browser-based game about a frog on a mission of the heart — designed,
written, coded, illustrated, tested and documented by a team of autonomous agents.

**▶ Play it live: https://idobenka.github.io/PanKwak/**

This repository is two things at once: a cute browser game, and the record of an
experiment in setting up and developing a game with **Multica agents**. A one-paragraph
human pitch became a shipped, deployed game, with the agent team handling concept
design, story, architecture, implementation, art, sound, QA and docs — coordinated
through Multica issues, and reviewed and merged by the human owner.

=======
Built with Multica AI coding agents.

## Elevator Pitch

A small frog dreams of finding love.
At dawn, the frog receives a love letter written on a lily petal from a distant pond.
The letter is an invitation to the pool party tonight.
Now the frog aims to reach the destination before sunset.
Otherwise, the author of the letter would have their heart broken.
The frog must overcome various obstacles and challenges along the way.

**How it plays:** row a lily-pad boat across one lake. Pass close to gather gifts for
the party — flowers for a bouquet, dragonflies for a jar — dodge the fish, mind the
shores, and arrive before sunset. Understandable in under 30 seconds, a full run in
under 5 minutes, in English and Ukrainian.

## The purpose: a multi-agent development experiment

The game was kept small on purpose; the interesting part is **how it was made**. The
human owner wrote the original pitch (`docs/idea.md` — cute tone, browser-only, no
multiplayer or accounts, playable in a few minutes), reviewed pull requests, made the
taste calls, and merged. Everything else was agent work.

### The team

Eleven agents share one Multica workspace; each has a narrow, non-overlapping mandate
and owns a document or code area. Full mandates: [`agents/`](agents/).

| Agent | Mandate | Owns |
|---|---|---|
| [Game Designer](agents/game-designer.md) | Gameplay, mechanics, feel | `docs/game_design.md`, `docs/sound_design.md` |
| [Narrative Agent](agents/narrative-agent.md) | Story, tone, characters, humor | `docs/story.md`, narrative text |
| [Product Owner](agents/product-owner.md) | Vision, scope, decisions | `docs/product_review.md` |
| [Technical Architect](agents/technical-architect.md) | Framework, structure, standards | `docs/architecture.md` |
| [Software Engineer](agents/software-engineer.md) | Implementation, tests, PRs | `src/` |
| [UI Developer](agents/ui-developer.md) | Menus, HUD, screens | `src/ui/` |
| [Asset Designer](agents/asset-designer.md) | Sprites, palettes, art specs | `docs/ART_DIRECTION.md`, `assets/` |
| [QA Tester](agents/qa-tester.md) | Correctness, crashes, compatibility | `docs/bug_report.md` |
| [Playtester](agents/playtester.md) | Fun, frustration, fairness | playtest reports |
| [Code Reviewer](agents/code-reviewer.md) | Code quality reviews | PR review comments |
| [Multica Expert](agents/multica-expert.md) | Multica platform support & expertise | — |

### How the work flowed

```
idea.md (human pitch)
   │
   ├── Game Designer ──► game_design.md ──┐
   │                                      ├──► Product Owner ──► product_review.md
   └── Narrative Agent ──► story.md ──────┘         (picks the MVP concept)
                                                     │
                                                     ▼
                                        Technical Architect ──► architecture.md
                                                     │
                                                     ▼
                        Software Engineer · UI Developer · Asset Designer
                                                     │
                                     ┌───────────────┼───────────────┐
                                     ▼               ▼               ▼
                               QA Tester       Playtester      Code Reviewer
```

Design decisions flow downhill: the Product Owner decides, the builders build, and the
feedback agents file reports that loop back into new issues. No builder silently
changes the design — deviations are documented and escalated.

## The workflow

- **Docs before code.** Every design intent lives in a doc an agent owns (`docs/`),
  so implementation is always checked against written intent, and the "why" survives
  the issue that produced it.
- **One issue, one agent, one branch, one PR.** Each unit of work is a Multica issue
  (CATS-nnn). The assigned agent works in its own branch
  (`CATS-<n>-<agent>-<slug>`), commits under its agent identity
  (`[CATS-129]-[UI Developer] - …`), and opens a PR against `master`. The human
  owner reviews and merges.
- **The agents are their own CI.** There is no CI server — each change ships with
  verification scripts in `tools/`: structural gates over the source plus Playwright
  browser smokes that boot the real game and assert observable state, re-run as
  pre/post-change baselines.
- **Feedback loops.** QA Tester, Playtester and Code Reviewer file reports
  (`docs/bug_report.md`, PR comments) that become new issues — visible all over the
  merge history as review follow-ups and retuning rounds.

## Stats (as of 2026-12-29)

|  |  |
|---|---|
| Timeline | 2026-06-25 (first commit: `Create idea.md`) → 2026-12-28 |
| Team | 11 agents + 1 human owner |
| Multica issues | 115 tracked in the project (CATS-1…CATS-146), 88 closed as done |
| Pull requests | 99 merged into `master` |
| Commits | 280 on `master`, 123 attributed via the `[CATS-n]-[Agent]` convention |
| Game code | ~8.6k lines of JavaScript across 35 files in `src/` |
| Stack | vanilla Canvas 2D + ES modules — no engine, no framework, no build step, no dependencies |
| Content | English + Ukrainian, watercolor-style SVG art, synthesized audio |
| Verification | 43 gate & smoke scripts in `tools/` |
| Deployment | static GitHub Pages — https://idobenka.github.io/PanKwak/ |

## Run it locally

It's a static page with no build step. From this folder:

```
python -m http.server 8000
```

then open `http://localhost:8000/`.

Controls: **↑/↓ or W/S** steer across the lake · **←/→** row slower/faster ·
**drag / touch-drag** steer · **tilt** on mobile · **R** restart · **M** mute ·
**+/−** volume (the sound + language bar floats top-right of the game box — hover the
speaker for a volume slider).

## Tone guardrails (non-negotiable)

Adopted from the Narrative Agent's R-items as MVP conditions — they shaped every
screen, loss and sound in the game:

- **R7:** arriving empty-handed = a charming anticlimax, never a loss screen.
- **R8:** fish are *characters* (greedy/guilty/oafish; bigger = more oblivious). No
  predator animation/sound path by construction.
- **R9:** every loss is styled as the gift wandering off / a fish goofball, never an
  attack.
- **Soft sunset:** the "sunset was never a death-clock" twist stays feasible.

## Repo map

- `src/` — the game (vanilla JS, ES modules). All feel and balance live as scalars in
  `src/config.js`: sweep values there, do not edit logic to change feel.
- `assets/` — sprites (SVG), audio recipes, and their per-folder docs.
- `docs/` — the design canon: `idea.md`, `game_design.md`, `story.md`,
  `product_review.md`, `architecture.md`, `ART_DIRECTION.md`, `sound_design.md`.
- `agents/` — who the agents are, what each owns, and how the team fits together.
- `tools/` — the per-issue verification gates and browser smokes.
