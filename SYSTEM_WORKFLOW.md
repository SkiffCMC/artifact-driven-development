# Artifact-Driven Development (ADD) — Master System Workflow

**Artifact-Driven Development (ADD)** is a deterministic, contract-first engineering methodology designed to eliminate LLM abstraction drift, prevent PR scope creep, and enforce least-privilege automation across four independent operational pipelines: **Full ADD**, **ADD-Light**, **ADD-Reverse**, and **ADD-Deployment**.

## Core Principles

1. **Specifications Are Truth; Code Is Ephemeral:** Business requirements (`AL6`), machine-verifiable boundaries (`AL5`), and architectural blueprints (`AL4`) are the permanent source of truth. Implementation code (`AL2`) is an expendable artifact generated to satisfy contracts.
2. **Context Pruning & Layer Isolation:** Agents operate strictly within their designated Artifact Layer (`AL` or `DL`). Downstream agents never guess upstream intent; upstream analysts never leak technical implementation details.
3. **Contract Tiering & Core-by-Default (`@core` vs `@edge`):** Fast PR gates (`pnpm test:core`) run all `*.core.spec.ts` files **plus** any standard `*.spec.ts`/`*.test.ts` files not explicitly suffixed with `.edge.`. Exhaustive corner cases (`*.edge.spec.ts`) run in nightly regressions and pre-release gates (`pnpm test:all`).
4. **Reviewable Diff Hygiene & Comment Minimalism (`AL1.2` & `AL1`):** Oversized working changes are sliced post-implementation into trunk-safe, feature-flagged Stacked PRs (`< 250` pure LOC per slice). Code must be self-explanatory with minimal, strictly English one-line comments.
5. **Standalone Deployment & Least Privilege (RBAC):** Release execution (`ADD-Deployment`) is decoupled from build-time generation and segmented by step-level blast radius (`GREEN`, `YELLOW`, `RED`).

---

## End-to-End Architecture Overview

```text
====================================================================================================
1. BUILD-TIME PIPELINE (Full ADD)
====================================================================================================
[AL7: Raw Intent]
       │
       ▼  (al7-to-al6-agent.md)
[AL6: Tiered BDD Requirements (@core / @edge) + Alignment Self-Audit]
       │
       ▼  (al6-to-al5-agent.md)
[AL5: Zero-Trust Contracts — Zod Schemas, data-qa Maps, *.core.spec.ts & *.edge.spec.ts]
       │
       ▼  (al5-to-al4-agent.md)
[AL4: Architectural Blueprint & Blast Radius Spec]
       │
       ▼  (al4-to-al3-agent.md)
[AL3: Execution Routing & Context Pruning]
       │
       ▼  (al3-to-al2-tester-agent.md, al3-to-al2-coder-agent.md)
[AL2: Ephemeral Implementation Code (TDD Loop until AL5 Specs are Green)]

====================================================================================================
2. QUALITY, HYGIENE & REMEDIATION GATES
====================================================================================================
[AL2: Green Implementation]
       │
       ▼  (al1-5-test-trimmer.md)
[AL1.5: Test Trimming — Deduplicate Zod-covered assertions & compress @edge into it.each]
       │
       ▼  (al1-2-pr-slicer.md)
[AL1.2: Stacked PR Slicer — Pure LOC Gate (<250 Green | 250-499 Evaluate | >=500 Mandatory Split)]
       │
       ▼  (al1-linter.md)
[AL1: AST Linting, Type-Check & One-Line Comment Gate — Run per PR slice]
       │
       ▼  (al0-reviewer.md)
[AL0: Artifact-Scoped Code Review — Run per PR slice]
       ├──▶ In-Scope Violations ──▶ Block PR slice until fixed
       └──▶ Out-of-Scope / Legacy Debt ──▶ Append to docs/al7-intent/tech-debt-backlog.md

====================================================================================================
3. DEPLOY-TIME PIPELINE (Standalone ADD-Deployment: Step-Level RBAC Orchestration)
====================================================================================================
[Approved PR + AL6/AL5/AL4 Artifacts]
       │
       ▼  (dl4-to-dl3-release-planner.md)
[DL4 -> DL3: Expand-and-Contract Runbook & Step-Level RBAC Routing]
       │
       ▼  (DL2 Atomic Execution)
       ├──▶ 🟢 GREEN Agent (deploy-green.md)  ──▶ Stateless rollouts (100% Autonomous)
       ├──▶ 🟡 YELLOW Agent (deploy-yellow.md) ──▶ Feature Flags / Canary (Smoke Check + Flag Gate)
       └──▶ 🔴 RED Agent (deploy-red.md)      ──▶ DB Migrations / Infra (Backup + Human Approval)
```

---

## Operating Modes & Four Independent Pipelines

### Pipeline 1: Full ADD (New Features & Architectural Changes)
Used when introducing new domain capabilities, stateful storage, or external integrations (~20–30% of engineering tasks).

1. **AL7 $\to$ AL6 (`al7-to-al6-agent.md`):** Converts raw stakeholder intent into Ubiquitous Language, User Stories, and BDD Acceptance Criteria. Every scenario MUST be tagged `@core` or `@edge`.
2. **AL6 $\to$ AL5 (`al6-to-al5-agent.md`):** Generates Zod schemas, `data-qa` dictionaries, and isolated test files (`*.core.spec.ts` for fast PR checks; `*.edge.spec.ts` for nightly regression).
3. **AL5 $\to$ AL4 (`al5-to-al4-agent.md`):** Produces the technical design blueprint (modules, state mutations, error boundaries).
4. **AL4 $\to$ AL3 $\to$ AL2:** Routes pruned context to `al3-to-al2-tester-agent.md` and `al3-to-al2-coder-agent.md` to implement code until all AL5 tests pass.
5. **Post-Processing (`AL1.5` $\to$ `AL1.2` $\to$ `AL1` $\to$ `AL0`):**
   - `AL1.5` trims redundant tests and compresses `@edge` cases via `it.each`.
   - `AL1.2` measures Pure Production LOC (excluding tests and `i18n`): keeps `< 250` LOC as 1 PR, evaluates slicing for `250–499` LOC, and enforces sequential trunk-safe Stacked PRs (`< 250` LOC each, hidden behind preprod/disabled flags if premature) for `>= 500` LOC (escalating to human only if semantically unsliceable).
   - `AL1` enforces AST lint/format rules, strict TypeScript checks, and minimalist English one-line comments.
   - `AL0` runs a strict artifact-scoped review per slice and offloads out-of-scope debt to `docs/al7-intent/tech-debt-backlog.md`.

### Pipeline 2: ADD-Light (Bugfixes & Micro-Adjustments)
Used for deterministic bugfixes and localized behavior tweaks (~70–80% of engineering tasks). Bypasses heavy `AL6` and `AL4` ceremonies.

1. **AL7 $\to$ AL5 (Triggered Bugfix):** Reproduce the bug directly as a failing contract test in `*.core.spec.ts` (Loot Filter).
2. **AL5 $\to$ AL2:** Modify implementation code until the failing test turns green.
3. **AL1.5 $\to$ AL1.2 $\to$ AL1 $\to$ AL0:** Optionally downgrade low-probability corner tests to `*.edge.spec.ts` during trimming, verify PR size (`< 250` LOC), run linter, and pass scoped review.

### Pipeline 3: ADD-Reverse (Auditing Non-ADD Pull Requests)
Used to audit standard PRs or legacy changes without forcing contributors to write upfront artifacts.

1. **Step 1 — Structural Decompilation (`rev-al2-to-al4-al5-agent.md`):** Reads raw `git diff` *blindly* (without viewing the ticket) to extract factual architecture changes (`Reconstructed AL4`) and actual input validation/test coverage (`Reconstructed AL5`).
2. **Step 2 — Behavioral Synthesis (`rev-al4-al5-to-al6-agent.md`):** Strips the raw diff and translates `Reconstructed AL4/AL5` into honest `@core`/`@edge` BDD scenarios (`Reconstructed AL6`).
3. **Step 3 — Semantic Diff Audit (`rev-al6-5-semantic-critic-agent.md`):** Compares the original ticket (`AL7`) against `Reconstructed AL6/AL4`, flagging **Omissions**, **Silent Scope Creep** (routed to `tech-debt-backlog.md`), **Contract Gaps**, and **Implicit Architectural Decisions**.

### Pipeline 4: ADD-Deployment (Standalone Release & Rollout Orchestration)
Executes independently after PR merge to safely roll out changes to production environments.

1. **DL4 $\to$ DL3 (`dl4-to-dl3-release-planner.md`):** Evaluates Blast Radius, builds an Expand-and-Contract runbook (`docs/dl4-release-plans/<release-id>.md`), and assigns every atomic step to `GREEN`, `YELLOW`, or `RED`.
2. **DL2 Atomic Execution:**
   - `deploy-green.md` autonomously rolls out stateless steps with health checks and automatic rollback on failure.
   - `deploy-yellow.md` handles Feature Flags and canary traffic shifts after `pnpm test:all`, gating 100% production exposure behind smoke/telemetry checks and instant kill-switch rollback.
   - `deploy-red.md` executes high-risk DB migrations and infra mutations only after `pnpm test:all`, verified backup/snapshot, lock-safety check, and explicit human operator authorization.

---

## CI/CD & Test Tiering Matrix

| Execution Trigger | Test Suite Command | Quality & Review Gates | Deployment Routing |
| :--- | :--- | :--- | :--- |
| **On Pull Request** | `pnpm test:core` (`*.core.spec.ts` + all non-`.edge.` specs) | `AL1.2` Size Check + `AL1` Linter + `AL0` Scoped Review (or `ADD-Reverse` Critic) | Handed off to `ADD-Deployment` post-merge |
| **Nightly Cron (`02:00 UTC`)** | `pnpm test:all` (All `core`, standard, and `*.edge.spec.ts` suites) | Failures auto-logged to `docs/al7-intent/tech-debt-backlog.md` | None (Diagnostic) |
| **Production Release** | `pnpm test:all` (Mandatory before any `YELLOW` or `RED` step) | `dl4-to-dl3-release-planner.md` Runbook verified | `GREEN` (Auto) / `YELLOW` (Flag Gate) / `RED` (Backup + Approval) |

---

## Repository Directory Map

```text
.
├── .ag/
│   └── agents/
│       ├── al7-to-al6-agent.md              # System Analyst (@core/@edge BDD + Audit)
│       ├── al6-to-al5-agent.md              # QA & Contract Gatekeeper (Zod, data-qa, split specs)
│       ├── al5-to-al4-agent.md              # Software Architect (Design Blueprint)
│       ├── al4-to-al3-agent.md              # Context Router
│       ├── al3-to-al2-tester-agent.md       # TDD Implementation Tester
│       ├── al3-to-al2-coder-agent.md        # TDD Implementation Coder
│       ├── al1-5-test-trimmer.md            # Post-Green Test Optimizer
│       ├── al1-2-pr-slicer.md               # Stacked PR Decomposer (<250 | 250-499 | >=500 LOC)
│       ├── al1-linter.md                    # AST Linter, Type-Check & One-Line Comment Gate
│       ├── al0-reviewer.md                  # Artifact-Scoped PR Reviewer
│       ├── rev-al2-to-al4-al5-agent.md      # Reverse-ADD Step 1: Blind Decompiler
│       ├── rev-al4-al5-to-al6-agent.md      # Reverse-ADD Step 2: Behavioral Synthesizer
│       ├── rev-al6-5-semantic-critic-agent.md # Reverse-ADD Step 3: Semantic Diff Critic
│       ├── dl4-to-dl3-release-planner.md    # Step-Level Release Architect & RBAC Router
│       ├── deploy-green.md                  # Tier 1 Autonomous Executor
│       ├── deploy-yellow.md                 # Tier 2 Canary / Feature Flag Executor
│       └── deploy-red.md                    # Tier 3 Critical Infra / DB Executor
├── contracts/                               # AL5 Source of Truth (Zod, data-qa, *.core/edge.spec.ts)
├── docs/
│   ├── al7-intent/
│   │   └── tech-debt-backlog.md             # Auto-captured out-of-scope findings & nightly edge failures
│   ├── al6-requirements/                    # Approved BDD specifications
│   ├── al4-design/                          # Approved architectural blueprints
│   └── dl4-release-plans/                   # Generated step-level release runbooks
├── src/                                     # AL2 Ephemeral Implementation
├── .agrules                                 # Global agent invariants & coding rules
└── SYSTEM_WORKFLOW.md                       # This master specification
```

---

## Handshake & State Verification Protocol

Every agent transition MUST emit a standardized state block (`[AL STATE CHECK]`, `[REVERSE-AL STATE CHECK]`, or `[DL STATE CHECK]`) at the top or bottom of its output. CI/CD pipelines and orchestrators parse these blocks to enforce layer invariants, verify test tier splits, validate PR slice sizes, and route deployment steps without human guesswork.
