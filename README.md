<div align="center">

<img src="assets/logo.svg" alt="AGY-Loop — Multi-Model Adversarial Workflow for Antigravity" width="100%">

### Cross-Model Plan Hardening & Atomic Code Verification for Antigravity

[![Platform: Antigravity](https://img.shields.io/badge/Platform-Antigravity-38bdf8?style=flat-square)](skills/agy-loop/SKILL.md)
[![Models: Gemini + Claude Opus](https://img.shields.io/badge/Models-Gemini_4_Argon_%7C_Claude_Opus_5.5_%7C_Gemini_4_Hydrogen-818cf8?style=flat-square)](skills/agy-loop/references/antigravity.md)
[![Python: 3.10+](https://img.shields.io/badge/Python-3.10%2B-10b981?style=flat-square)](requirements-dev.txt)
[![License: MIT](https://img.shields.io/badge/License-MIT-f97316?style=flat-square)](./LICENSE)

[**Overview**](#overview) · [**Business Value & Use Cases**](#business-value--use-cases) · [**How It Works**](#how-it-works) · [**Technical Details**](#technical-details) · [**Getting Started & Usage**](#getting-started--usage) · [**Origin & Credits**](#origin--credits)

</div>

---

## Overview

**AGY-Loop** is a structured, multi-model software engineering workflow designed for **Antigravity**. It enforces strict role separation between planning, adversarial plan review, incremental implementation, and per-change code inspection across two independent model families (**Google Gemini** and **Anthropic Claude**).

> **Core Principle:** *Whoever plans it never approves it. Whoever builds a change never grades it.*

Instead of allowing a single AI session to draft a vague plan, write hundreds of lines of code at once, and grade its own work, **AGY-Loop** locks down a function-by-function specification before a single line of code is written—and then verifies implementation **one atomic change and one test at a time** using a fresh reviewer instance for every diff.

> **Origin Note:** **AGY-Loop** was created based on [**`claudex-loop`**](https://github.com/chaseai-yt/claudex-loop) (originally developed by Chase AI), adapting its adversarial cross-model verification methodology to the **Antigravity** multi-agent environment with dedicated Gemini and Claude Opus role pairings and one-change-at-a-time review gates.

### Included Skills

| Skill | Purpose | Runtime & Dependencies |
|---|---|---|
| [`agy-loop`](skills/agy-loop/SKILL.md) | **Primary Workflow:** Antigravity planning, independent plan approval, and one-change-at-a-time implementation & review | Antigravity with Gemini 4 Argon, Gemini 4 Hydrogen, and Claude Opus 5.5 |
| [`agy-loop-route`](skills/agy-loop-route/SKILL.md) | **Standalone Task Router:** Recommends the right model/role for a task or executes a single scoped handoff | Self-contained instruction skill; CLI required only when delegating |
| [`codex-review`](skills/codex-review/SKILL.md) | **Legacy Compatibility:** Read-only cross-provider plan review via Claude Code / Codex CLI | Shared Python CLI runner (`Python 3.10+`), Claude Code, and Codex |
| [`codex-build`](skills/codex-build/SKILL.md) | **Legacy Compatibility:** Delegated build & inspection via Claude Code / Codex CLI | Shared Python CLI runner (`Python 3.10+`), Claude Code, and Codex |

---

## Business Value & Use Cases

### Why Teams Use AGY-Loop

| Challenge in Standard AI Coding | How AGY-Loop Solves It | Business Impact |
|---|---|---|
| **Self-Confirmation Bias** — A single model repeats its own blind spots when reviewing code it just wrote. | **Cross-Family Adversarial Gates** — Gemini plans and builds; separate, read-only Claude Opus 5.5 instances challenge both the plan and every code diff. | Higher defect detection before merge; fewer subtle logic bugs escaping to production. |
| **Unreviewable "Big-Bang" Diffs** — Agents modify 15 files at once, making human and automated review unreliable. | **Atomic 1-Change / 1-Test Loop** — The developer implements exactly one planned function change, runs its dedicated test, and waits for a fresh review. | Contained blast radius; instant root-cause isolation when a test or review fails. |
| **Spec Drift & Unverified Edits** — Implementation quietly diverges from the original architecture or skips edge cases. | **Cryptographic Plan Binding (`SHA-256`)** — Any edit to `PLAN.md` invalidates prior approval. Every function must map to observable behavior and a named test. | Predictable delivery aligned with explicit acceptance criteria. |
| **Zero Audit Trail** — Decisions, rejected alternatives, and skipped checks disappear in chat history. | **Append-Only Governance Log** — `PLAN-REVIEW-LOG.md` records environment inventory, plan hashes, findings, test outputs, and per-change verdicts. | Full traceability for engineering reviews, handoffs, and compliance audits. |

### Key Use Cases

1. **Production-Critical Features & Architecture Changes**
   - Designing and shipping features that touch core domain logic, APIs, billing, permissions, or state machines where silent regressions are unacceptable.
2. **High-Risk Refactorings & Migrations**
   - Breaking down database schema migrations, protocol upgrades, or legacy module replacements into individually verified, test-backed steps.
3. **Security-Sensitive & Compliance-Bound Engineering**
   - Maintaining an auditable record (`PLAN.md` + `PLAN-REVIEW-LOG.md`) showing independent model sign-off and test verification for every code modification.
4. **Cost-Aware Day-to-Day Task Triage (`agy-loop-route`)**
   - Using [`agy-loop-route`](skills/agy-loop-route/SKILL.md) when you only need a fast model recommendation, a second opinion on a tricky bug, or a single bounded delegation without invoking the full multi-stage loop.

---

## How It Works

<div align="center">
<img src="assets/run.svg" alt="AGY-Loop Session Trace in Antigravity" width="92%">
</div>

### Fixed Antigravity Role Pairing

Every stage in **AGY-Loop** uses a strict, non-substitutable role, model, and thinking configuration inside Antigravity. If a required model or thinking mode cannot be selected or verified, execution stops immediately and reports the blocker rather than silently downgrading.

| Stage | Antigravity Role | Instance Policy | Model | Thinking Mode |
|---|---|---|---|---|
| **Phase 0–1 · Planning** | Planner | Instance 1 | **Gemini 4 Argon** | `High` |
| **Phase 2 · Plan Approval** | Plan Reviewer | Separate Reviewer Instance | **Claude Opus 5.5** | `High` |
| **Phase 3 · Implementation** | Developer | Developer Role | **Gemini 4 Hydrogen** | `Medium` |
| **Phase 3 · Diff Inspection** | Change Reviewer | **New Instance per Change** | **Claude Opus 5.5** | `High` |

### End-to-End Workflow Architecture

```mermaid
flowchart LR
    R["Phase 0: Recon & Agent/Skill Inventory (Gemini 4 Argon · High)"] --> P["Phase 1: Write Per-Function Plan & Test Matrix (PLAN.md)"]
    P --> V["Phase 2: Adversarial Plan Review (Claude Opus 5.5 · High)"]
    V -- "REVISE" --> P
    V -- "APPROVED (SHA-256 Locked)" --> D["Phase 3: Implement 1 Atomic Change (Gemini 4 Hydrogen · Medium)"]
    D --> T["Run Named Test for That Change"]
    T --> C["Fresh Claude Opus 5.5 (High) Instance Reviews Diff + Test Output"]
    C -- "REVISE" --> D
    C -- "APPROVED" --> N{"More Planned Changes?"}
    N -- "Yes" --> D
    N -- "No" --> F["Phase 4: Run Full Proof Suite & Inspect Complete Diff"]
```

### The Five Phases in Detail

1. **Phase 0 — Reconnaissance & Environment Inventory**
   - Gemini 4 Argon (`High`) inspects relevant source files, callers, tests, and repository instructions.
   - It inventories **all** agents and skills available in the developer environment (including workspace-local `.agent` skills), uses every applicable capability during reconnaissance, and logs any invocation limitations in `PLAN-REVIEW-LOG.md`.
2. **Phase 1 — Per-Function Plan (`PLAN.md`)**
   - Gemini 4 Argon authors a concrete engineering specification containing goals, acceptance criteria, non-goals, confirmed assumptions, material risks, proof commands, and an ordered **per-function implementation matrix** mapping every file and function to its expected observable behavior and covering test.
3. **Phase 2 — Independent Plan Approval**
   - A separate, read-only Claude Opus 5.5 (`High`) instance audits `PLAN.md` against the actual codebase and returns `APPROVED`, `REVISE`, or `BLOCKED` with evidence-backed findings.
   - Once approved, the exact path and `SHA-256` digest of `PLAN.md` are recorded in `PLAN-REVIEW-LOG.md`. Any subsequent edit to the plan invalidates approval and requires re-review.
4. **Phase 3 — Incremental Implementation & Fresh Per-Change Review**
   - Gemini 4 Hydrogen (`Medium`) implements **one** atomic change from the approved table and runs its named test.
   - A **brand-new** Claude Opus 5.5 (`High`) instance inspects the diff since the last checkpoint, the plan entry, surrounding code, and actual test output.
   - Only after an explicit `APPROVED` verdict does the developer proceed to the next planned change. Fixes triggered by `REVISE` also require a fresh Opus reviewer instance.
5. **Phase 4 — Final Verification**
   - After all individual changes pass inspection, the workflow runs the repository's full proof suite (`PROOF_CMD`) and inspects the complete working tree diff (including staged, deleted, and untracked files).

### Standalone Task Routing (`agy-loop-route`)

When a task does not require the full multi-stage loop, [`agy-loop-route`](skills/agy-loop-route/SKILL.md) provides lightweight task triage and optional one-off handoffs:

```text
agy-loop-route: Who should handle this CSV import feature? Prioritize cost.
agy-loop-route: Recommend a second opinion on this plan before we build.
agy-loop-route: Pick a suitable model and have it diagnose this failing test read-only.
```

---

## Technical Details

### Repository Structure

```text
AGY-Loop/
├── .claude-plugin/           # Claude Code plugin & marketplace manifests
├── .codex-plugin/            # Codex plugin packaging manifest
├── assets/                   # SVG visual assets (hero banner & session trace)
├── skills/
│   ├── agy-loop/             # Primary Antigravity workflow skill
│   │   ├── SKILL.md          # Phase 0–4 orchestration instructions
│   │   ├── ADR-FORMAT.md     # Architecture Decision Record template
│   │   ├── CONTEXT-FORMAT.md # Context handoff specification
│   │   ├── references/
│   │   │   ├── antigravity.md # Normative Antigravity workflow & plan contract
│   │   │   ├── build.md       # Legacy CLI build reference
│   │   │   └── runtime.md     # Legacy CLI runtime reference
│   │   └── scripts/
│   │       └── runner.py      # Shared CLI runner for legacy compatibility skills
│   ├── agy-loop-route/       # Standalone model-routing & single-handoff skill
│   ├── codex-review/         # Legacy Claude Code / Codex CLI review skill
│   └── codex-build/          # Legacy Claude Code / Codex CLI build skill
├── legacy/                   # Archived grill-me-codex / grill-with-docs-codex skills
├── scripts/
│   └── validate.py           # Frontmatter, markdown link, and manifest validator
└── tests/
    └── test_runner.py        # 37 contract tests using disposable Git repos
```

### Required Plan Contract (`PLAN.md`)

Every plan produced in Phase 1 must include a structured implementation table with one row per changed function or atomic unit (see the [complete Antigravity contract](skills/agy-loop/references/antigravity.md)):

| Order | File | Function / Change Unit | Expected Output or Observable Behavior | Covering Test | Acceptance Check |
|---|---|---|---|---|---|
| `1` | `src/module.py` | `parse_row` | Returns normalized dict; raises `ValueError` on missing key | `tests/test_module.py::test_parse_row` | Exit `0` + assertion on malformed input |

### Workflow Controls & Parameters

| Parameter | Default | Description |
|---|---|---|
| `mode` | `full` | `full` runs Phases 0–4; `review` starts at Phase 2 from an existing plan |
| `plan` / `PLAN_FILE` | `PLAN.md` | Path to the specification file carried across all phases |
| `log` / `LOG_FILE` | `PLAN-REVIEW-LOG.md` | Append-only audit log of agent inventory, hashes, tests, and verdicts |
| `inspect` | `required` | Mandatory per-change Claude Opus 5.5 review gate (cannot be disabled) |
| `proof` / `PROOF_CMD` | *From plan / repo* | Full verification command(s) executed in Phase 4 |

### Review Verdicts & Security Guarantees

- **`APPROVED`**: No unresolved material defects found for the exact plan hash or change snapshot inspected. Does not cover subsequent edits.
- **`REVISE`**: Concrete, evidence-backed defects identified. Requires targeted updates and a fresh review round.
- **`BLOCKED`**: Missing context, unavailable model/mode, or broken environment. Execution halts immediately—never treated as approval.
- **Legacy CLI Runner Hardening ([`runner.py`](skills/agy-loop/scripts/runner.py))**: For the standalone `codex-review` and `codex-build` compatibility commands, the Python runner enforces `SHA-256` plan binding, stores run artifacts outside the target repository checkout, disables user hooks and external MCP servers during read-only inspections, and verifies complete Git working-tree snapshots.

---

## Getting Started & Usage

### Prerequisites

- **For the primary `agy-loop` workflow:**
  - **Antigravity** with access to **Gemini 4 Argon** (`High`), **Gemini 4 Hydrogen** (`Medium`), and **Claude Opus 5.5** (`High`).
- **For legacy CLI compatibility skills (`codex-review`, `codex-build`):**
  - **Python 3.10+**, **Git**, **Claude Code CLI**, and **Codex CLI**.

### 1. Install in Antigravity (Recommended)

Install `skills/agy-loop/` as a workspace skill inside your target project so `SKILL.md` and `references/` are available to the planner, developer, and reviewers:

```bash
# Run from your target project workspace
mkdir -p .agent/skills/agy-loop
cp -R /path/to/AGY-Loop/skills/agy-loop/. .agent/skills/agy-loop/
```

*(Optional)* Also copy `agy-loop-route` if you want standalone task routing inside the workspace:

```bash
mkdir -p .agent/skills/agy-loop-route
cp -R /path/to/AGY-Loop/skills/agy-loop-route/. .agent/skills/agy-loop-route/
```

### 2. Install for Claude Code or Codex

#### Via Claude Code Plugin Commands

```text
/plugin marketplace add rafalmadej1/AGY-Loop
/plugin install agy-loop@agy-loop
```

#### Manual Skill Copy (macOS / Linux / Windows)

```bash
# macOS / Linux — run from the AGY-Loop repository root
mkdir -p ~/.agents/skills ~/.claude/skills
cp -R skills/. ~/.agents/skills/
cp -R skills/. ~/.claude/skills/
```

```powershell
# Windows PowerShell — run from the AGY-Loop repository root
New-Item -ItemType Directory -Force "$env:USERPROFILE\.agents\skills", "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse -Force skills\* "$env:USERPROFILE\.agents\skills\"
Copy-Item -Recurse -Force skills\* "$env:USERPROFILE\.claude\skills\"
```

### 3. Usage Examples

#### Run the Full Antigravity Workflow

```text
agy-loop this feature in Antigravity — plan and implement it using the required roles
```

#### Review and Build from an Existing Plan in Antigravity

```text
agy-loop this plan in Antigravity, mode=review plan=docs/migration.md log=docs/migration-review-log.md
```

#### Use Standalone Task Routing (`agy-loop-route`)

```text
agy-loop-route: Recommend whether to keep this refactoring on the current model or delegate a read-only architectural review.
```

#### Run Legacy CLI Compatibility Commands

```text
codex-review this existing plan with the legacy CLI workflow
codex-build this approved work order with the legacy CLI workflow
```

### 4. Development & Verification

To validate skill frontmatter, markdown links, plugin manifests, and run the automated contract test suite:

```bash
python -m pip install -r requirements-dev.txt
python scripts/validate.py
python -m unittest discover -s tests -v
```

Live CLI smoke-test records and historical validation notes are documented in [VALIDATION.md](VALIDATION.md).

---

## Origin & Credits

**AGY-Loop** was created based on [**`claudex-loop`**](https://github.com/chaseai-yt/claudex-loop) (and its earlier iterations `crucible` and `grill-me-codex`), adapting the multi-model adversarial planning and verification pattern into a dedicated **Antigravity** workflow with fixed Gemini 4 Argon, Gemini 4 Hydrogen, and Claude Opus 5.5 role gates.

- **Upstream Foundation (`claudex-loop`):** [Chase AI](https://youtube.com/@chaseai)
- **Legacy Interview Skills (`legacy/`):** © [Matt Pocock](https://github.com/mattpocock/skills) (MIT License)
- **Codex-as-Builder Pattern Inspiration:** [Peter Steinberger](https://github.com/steipete/agent-scripts)
- **Community Contributions & PR Reconciliation:** [@darian033](https://github.com/darian033), [@ujconsulting](https://github.com/ujconsulting), [@mraol08831](https://github.com/mraol08831), [@Dwodgaming](https://github.com/Dwodgaming), and [@tura-ai-agent](https://github.com/tura-ai-agent) — see [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) for details.

Licensed under the [MIT License](LICENSE).
