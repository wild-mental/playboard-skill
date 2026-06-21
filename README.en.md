![AI Skills for Everyone](author/wildmental-bjpark.png)

# playboard
> Skill for Cursor, Claude, Codex agents

**Language / 언어:** [한국어](README.md) · [English](README.en.md)

**A Skill that reproduces and operates PlayBoard — a Single Source of Truth (SoT) board where planning, issues, implementation status, schedule, technical policy, and the actual design substance all converge into one living surface — on your host project. Framework- and theme-agnostic. Supports Cursor, Claude Code, and Codex alike.**

PlayBoard is not a static document (README or planning doc) but a board that **derives and renders every screen from registries (structured data)**. Change a single line of data and every view updates simultaneously, so a **single board replaces** the planning doc, issue tracker, roadmap, technical design doc, design prototype, progress report, and coverage matrix. This skill is a comprehensive harness that bundles both the **spec to reproduce** that board and the **operation rules to keep it alive**.

---

## What this skill solves

### 1. First principle — everything displayed derives from the registries

> **Record facts in exactly one place across 6 registries, and let every view of the board compute and show them. Never hand-sync two places.**

The moment this principle breaks (the moment the board and reality drift apart), the 5 benefits below collapse all at once.

### 2. The 5 benefits one board replaces

| Traditional artifact | PlayBoard surface | Benefit |
|---|---|---|
| Planning doc·screen definition | Screen registry + `spec/:plane/:slug` | Unified single specification |
| Issue tracker·roadmap | Index dashboard + `plan`(DAG) + `schedule`(Wave) | Living dashboard |
| Technical design doc·security policy | `control-area/:area` + implementation stats matrix | mission-critical technical spec hub |
| Meeting materials·progress report | Every board surface (pinned per meeting) | PM·meeting tool (0 separate materials to produce) |
| Figma·design system | Screen demo `screens/:plane/:slug` + captures | Real-code-based identity sample |

### 3. Reproduction spec + operation rules = comprehensive harness

- **Build:** 6 registries → derived export → integrity tests → 10 routes + sticky nav → 5 client widgets plus static primitives → page composition → hybrid capture pipeline → governance transplant.
- **Operation:** update requirements·status·policy·design changes **in the same PR, simultaneously with the registries**, fix the status-transition convention, lock mission-critical decisions·promote gaps·bidirectional sync, production private by default·share preview URLs.
- **Verification:** enforce SoT integrity invariants + Board Health via tests and the companion subagent `playboard-integrity`.

### 4. Framework- and theme-agnostic

Aesthetics like color, font, and spacing are delegated to the host design system; the skill only specifies "which element is placed where, in what form, expressing what" along with the operation rules. There are only 5 interactive "islands" (nav·board toggle·matrix sort·diagram modal·mobile carousel) — everything else is static render, so it ports to any framework.

---

## Why a skill is needed

| Anti-pattern | Result | Correction |
|---|---|---|
| Updating registries separately from code | stale board → distrust | simultaneous update in the same PR |
| Recording the same fact redundantly in two places | drift | derive only (first principle) |
| Producing separate slides for meetings | source-of-truth fragmentation | use board surfaces as meeting materials |
| Neglecting captures | false identity samples | regenerate captures on implementation change |
| Leaving gaps empty and declaring "done" | hidden unresolved items | be honest about gaps, empty them via promotion |
| Recording security decisions only in docs | coverage not reflected | registry area notes + bidirectional sync |

This skill **nails down the patterns above as operation rules** and **enforces SoT integrity with automated checks** so the benefits don't leak.

---

## Quick start

### Prerequisites

- Cursor, Claude Code, or Codex
- A host project to reproduce PlayBoard on (any domain·stack)

### Installing the skill

Install the skill into one of two scopes: **personal** or **project**. Both scopes fetch only `SKILL.md` via `curl`. **Do not clone this entire repository into your working repo.**

| Tool | Personal path | Project path |
|------|-----------|---------------|
| Cursor | `~/.cursor/skills/playboard/` | `.cursor/skills/playboard/` |
| Claude Code | `~/.claude/skills/playboard/` | `.claude/skills/playboard/` |
| Codex | `~/.agents/skills/playboard/` | `.agents/skills/playboard/` |

#### Personal skill (recommended — no change to Git repo)

```bash
# Cursor
mkdir -p ~/.cursor/skills/playboard
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.cursor/skills/playboard/SKILL.md \
  -o ~/.cursor/skills/playboard/SKILL.md

# Claude Code
mkdir -p ~/.claude/skills/playboard
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.claude/skills/playboard/SKILL.md \
  -o ~/.claude/skills/playboard/SKILL.md

# Codex
mkdir -p ~/.agents/skills/playboard
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.agents/skills/playboard/SKILL.md \
  -o ~/.agents/skills/playboard/SKILL.md
```

#### Project skill (install into the project path)

```bash
# Cursor
mkdir -p .cursor/skills/playboard
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.cursor/skills/playboard/SKILL.md \
  -o .cursor/skills/playboard/SKILL.md

# Claude Code
mkdir -p .claude/skills/playboard
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.claude/skills/playboard/SKILL.md \
  -o .claude/skills/playboard/SKILL.md

# Codex
mkdir -p .agents/skills/playboard
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.agents/skills/playboard/SKILL.md \
  -o .agents/skills/playboard/SKILL.md
```

> **Reference bundled:** The **full version** of the per-page wireframes, field contracts, and operation rules lives in this repo's [`reference/`](reference/) (`PLAYBOARD_FINAL_SPEC_DEFINITION.md`, `PLAYBOARD_BENEFIT_N_OPERATION_RULE.md`). SKILL.md summarizes and references these — if you need deep reproduction, read the references and apply them as-is. If you only fetched SKILL.md via `curl`, pull them from the GitHub `reference/` URLs above.

#### After install

- **Cursor**: **Reload Window** once
- **Claude Code**: skill edits are reflected live during a session; a new top-level `.claude/skills/` added after the session starts may require a restart
- **Codex**: if the skill isn't visible, restart Codex

### How to use

Invoke it in a project where you want to reproduce·operate PlayBoard, and the Agent applies the build workflow and operation rules.

| Tool | Manual invocation |
|------|-----------|
| Cursor | `/playboard` |
| Claude Code | `/playboard` |
| Codex | `/skills` or `$playboard` |

**Example requests that apply:**

- "Build a PlayBoard (planning·implementation dashboard) for this project"
- "Set up the 6-registry and derived-view structure"
- "Add the implementation stats matrix and the mission-critical policy hub"
- "Check the board's integrity/health"

---

## Companion subagent — playboard-integrity

This skill includes by default a **companion subagent `playboard-integrity` for auditing SoT integrity·health** (`*/agents/playboard-integrity.md`). Invoke it at a pre-merge gate or in the evaluation step of a `/goal` loop to audit the PlayBoard registries **read-only** and return **GO / NO-GO**.

- **Integrity invariants** (any single violation → NO-GO): orphan references·acyclic DAG·exceptionStates·implLocation·flow planes·area note keys·satellite doc paths.
- **Board Health**: freshness·derivation consistency·coverage·gap hygiene·DAG health·capture currency·integrity tests green.
- Output (compact): `VERDICT / INVARIANTS / HEALTH / TOP_FIX / EVIDENCE`.

### Install

```bash
# Claude Code — native subagent (personal)
mkdir -p ~/.claude/agents
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.claude/agents/playboard-integrity.md \
  -o ~/.claude/agents/playboard-integrity.md

# Cursor — custom agent (personal)
mkdir -p ~/.cursor/agents
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.cursor/agents/playboard-integrity.md \
  -o ~/.cursor/agents/playboard-integrity.md

# Codex — audit harness (personal)
mkdir -p ~/.agents/agents
curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.agents/agents/playboard-integrity.md \
  -o ~/.agents/agents/playboard-integrity.md
```

For project scope, drop the `~/` and fetch to the same path (`.claude/agents/`, etc.) from the repo root.

### Per-vendor invocation·usage

| Tool | Mechanism | How to invoke |
|------|----------|-----------|
| **Claude Code** | native subagent | Dispatch via the Task tool with `subagent_type: playboard-integrity`. Receive GO/NO-GO at the `/goal` verification step or a pre-merge gate. |
| **Cursor** | custom agent | Register `.cursor/agents/playboard-integrity.md` as a custom agent and select it during the Agent-mode check step. |
| **Codex** | audit harness reference | Reference `.agents/agents/playboard-integrity.md` as a read-only evaluation prompt in the verification step of the build/operation loop. |

---

## Skill structure

```
.cursor/skills/playboard/SKILL.md          # skill for Cursor
.claude/skills/playboard/SKILL.md          # skill for Claude Code
.agents/skills/playboard/SKILL.md          # skill for Codex
.cursor/agents/playboard-integrity.md      # companion subagent (Cursor)
.claude/agents/playboard-integrity.md      # companion subagent (Claude Code)
.agents/agents/playboard-integrity.md      # companion subagent (Codex)
reference/PLAYBOARD_FINAL_SPEC_DEFINITION.md      # full reproduction spec
reference/PLAYBOARD_BENEFIT_N_OPERATION_RULE.md   # full benefits + operation rules
```

| Section (SKILL.md) | Contents |
|------|------|
| First principle & core properties | derive only · simultaneous multi-perspective representation · status consistency · exposure gate |
| 6 registries | Screen·Plane·Status·WorkItem·ControlArea·Flow field contracts |
| 10 routes & surfaces | index + 9 surfaces + sticky nav + 5 client widgets |
| Derivation algorithms | counts·coverage · Wave phase levels · matrix sort · exposure gate |
| Operation rulebook | SoT integrity · status/freshness · mission-critical · identity · exposure |
| Build workflow | 8-step reproduction sequence |
| Change-handling flow | per-change-type simultaneous-update mapping in the same PR |
| Operation routines & Board Health | per-meeting pinned surfaces + health check |
| Integrity invariants | 7 automated-check contracts |
| Companion subagent | `playboard-integrity` gate |

---

## Recommended for

- Teams suffering **drift** because planning doc·issues·code·schedule·policy run separately
- PMs who want to eliminate the cost of producing separate materials for every meeting
- Anyone who wants to track the **screen coverage of cross-cutting policies** like security·performance·disaster recovery
- Anyone who wants to use a **real-code demo** as an identity sample without a separate design tool

---

## References

- Bundled [`reference/`](reference/) — reproduction spec + full benefits·operation rules
- Cursor Agent Skills: [Creating Skills](https://docs.cursor.com)
- Claude Code Skills: [Extend Claude with skills](https://docs.anthropic.com/en/docs/claude-code/skills)
- Codex Agent Skills: [Agent Skills](https://developers.openai.com/codex/skills/)

---

## For LLMs

<!-- install-only; operational rules live in SKILL.md — load skill after install -->

```
skill=playboard
repo=https://github.com/wild-mental/playboard-skill
install.method=curl-only  # never clone this repo into user's project

flow:
  1. ask scope: "개인 스킬(~/, 모든 프로젝트) vs 프로젝트 스킬(./, 현재 repo만) 중 어디에 설치할까요?"
  2. ask tools: "Cursor / Claude Code / Codex 중 어떤 도구에 설치할까요?" (복수 선택 가능)
  3. run matching curl commands below; do not install both scopes unless user asks
  4. post_install steps; then load SKILL.md — do not infer rules from README

scope.user.paths:
  cursor=~/.cursor/skills/playboard/SKILL.md
  claude=~/.claude/skills/playboard/SKILL.md
  codex=~/.agents/skills/playboard/SKILL.md

scope.project.paths:
  cursor=.cursor/skills/playboard/SKILL.md
  claude=.claude/skills/playboard/SKILL.md
  codex=.agents/skills/playboard/SKILL.md

install.user.cursor=mkdir -p ~/.cursor/skills/playboard && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.cursor/skills/playboard/SKILL.md -o ~/.cursor/skills/playboard/SKILL.md
install.user.claude=mkdir -p ~/.claude/skills/playboard && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.claude/skills/playboard/SKILL.md -o ~/.claude/skills/playboard/SKILL.md
install.user.codex=mkdir -p ~/.agents/skills/playboard && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.agents/skills/playboard/SKILL.md -o ~/.agents/skills/playboard/SKILL.md

install.project.cursor=mkdir -p .cursor/skills/playboard && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.cursor/skills/playboard/SKILL.md -o .cursor/skills/playboard/SKILL.md
install.project.claude=mkdir -p .claude/skills/playboard && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.claude/skills/playboard/SKILL.md -o .claude/skills/playboard/SKILL.md
install.project.codex=mkdir -p .agents/skills/playboard && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.agents/skills/playboard/SKILL.md -o .agents/skills/playboard/SKILL.md

invoke.cursor=/playboard
invoke.claude=/playboard
invoke.codex=/skills|$playboard

post_install.cursor=Reload Window
post_install.claude=live reload; restart if new top-level .claude/skills/ after session start
post_install.codex=restart if skill not detected

reference_docs=reference/PLAYBOARD_FINAL_SPEC_DEFINITION.md (reproduction spec), reference/PLAYBOARD_BENEFIT_N_OPERATION_RULE.md (benefits + operation rules)  # full wireframes/contracts; fetch from repo when only SKILL.md is installed

companion_subagent=playboard-integrity  # read-only SoT-integrity + board-health auditor; returns GO/NO-GO
agent.paths.user:
  claude=~/.claude/agents/playboard-integrity.md
  cursor=~/.cursor/agents/playboard-integrity.md
  codex=~/.agents/agents/playboard-integrity.md
agent.install.user.claude=mkdir -p ~/.claude/agents && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.claude/agents/playboard-integrity.md -o ~/.claude/agents/playboard-integrity.md
agent.install.user.cursor=mkdir -p ~/.cursor/agents && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.cursor/agents/playboard-integrity.md -o ~/.cursor/agents/playboard-integrity.md
agent.install.user.codex=mkdir -p ~/.agents/agents && curl -fsSL https://raw.githubusercontent.com/wild-mental/playboard-skill/main/.agents/agents/playboard-integrity.md -o ~/.agents/agents/playboard-integrity.md
agent.invoke.claude=dispatch via Task tool as subagent_type: playboard-integrity (merge gate / /goal eval)
agent.output=VERDICT GO/NO-GO / INVARIANTS(1-7) / HEALTH / TOP_FIX / EVIDENCE  # read-only

contract:
  first_principle=everything displayed derives from the registries; never hand-sync two places
  registries=[Screen, Plane, Status, WorkItem, ControlArea, Flow]  # 6 registries = SoT
  routes=10 (index + plan + schedule + implement-summary + control-area/:area + spec/:plane/:slug + screens/:plane/:slug + scenario/:flow + ux-flow/:flow + mobile-flow/:flow); bad param => 404
  client_islands=[PlayBoardNav, ScreenBoard toggle, SortableMatrixTable, DiagramModal, MobileCarousel]  # everything else static
  status_convention=screen: planned->in-progress->implemented(merge)->verified(deploy-verified); workitem: not-started->review->done
  matrix_dot=controlAreaNotes[area] key existence drives the ● cell and the area "covered" count (single definition)
  wave=topo-level from work-item DAG (done=-1, review=0, not-started=max(unfinished deps)+1); same wave = parallel
  exposure_gate=isEnabled() = (env != production) OR (flag == true); production default 404
  governance=same-PR simultaneous update + bidirectional sync (satellite doc <-> registry) + gap promotion; mirror into CLAUDE.md/AGENTS.md
  integrity_invariants=[no orphan refs, acyclic DAG, valid exceptionStates, implLocation on implemented/verified, flow screens same-plane, control-area note keys defined, satellite doc paths exist]
  theme_agnostic=true  # shape/placement/representation spec only; color/font/spacing delegated to host design system
```

---

## License

[MIT License](LICENSE)
