# Artifact-Driven Development (ADD) — Master System Workflow

**Artifact-Driven Development (ADD)** is a deterministic, contract-first engineering methodology designed to reduce LLM abstraction drift, prevent PR scope creep, and enforce least-privilege automation across four independent operational pipelines: **Full ADD** (including the **BA Self-Service Track**), **ADD-Light**, **ADD-Reverse**, and **ADD-Deployment**.

## Core Principles

1. **Specifications Are Truth; Code Is Ephemeral:** Business requirements (`AL6`), machine-verifiable boundaries (`AL5`), and architectural blueprints (`AL4`) are the permanent source of truth. Implementation code (`AL2`) is an expendable artifact generated to satisfy contracts.
2. **Context Pruning & Layer Isolation:** Agents operate strictly within their designated Artifact Layer (`AL` or `DL`). Downstream agents never guess upstream intent; upstream analysts never leak technical implementation details.
3. **Contract Tiering & Core-by-Default (`@core` vs `@edge`):** Fast PR gates (`pnpm test:core`) run all `*.core.spec.ts` files **plus** any standard `*.spec.ts`/`*.test.ts` files not explicitly suffixed with `.edge.`. Exhaustive corner cases (`*.edge.spec.ts`) run in nightly regressions and pre-release gates (`pnpm test:all`).
4. **Reviewable Diff Hygiene & Comment Minimalism (`AL1-2` & `AL1`):** Oversized working changes (`Size L >= 500` pure LOC) are sliced post-implementation into trunk-safe, feature-flagged Stacked PRs (`Size S < 250` pure LOC per slice). Code must be self-explanatory with minimal, strictly English one-line comments.
5. **Standalone Deployment & Least Privilege (RBAC):** Release execution (`ADD-Deployment`) is decoupled from build-time generation and segmented by step-level runtime blast radius (`GREEN`, `YELLOW`, `RED`).
6. **Reference Stack Convention:** Specifications and agent prompts default to **TypeScript, Zod, ESLint, and `pnpm` (`test:core` / `test:all`)** as an executable reference baseline. Teams may substitute equivalent runtime validators, linters, and test runners without altering layer contracts.

---

## End-to-End Architecture Overview

```text
====================================================================================================
1. BUILD-TIME PIPELINES (Full ADD, BA Self-Service Track & ADD-Light)
====================================================================================================
[AL7: Raw Intent / Bug Report]
       │
       ├──▶ (Optional Value Gate: al7-5-intent-value-brief.md) [Recommended for non-trivial intents]
       │    [AL7-5: Intent & Value Brief — Provenance | Do-Nothing | Alternatives (Goal Fit × Simplicity)]
       │           ├──▶ PROCEED (Option #X) / NARROW SCOPE ──┐
       │           └──▶ NEEDS DATA / DROP (Won't Fix)         │
       │                                                      ▼
       ├──▶ (Feature / Change: al7-to-al6-agent.md)  ◀────────┘
       │    [AL6: Tiered BDD Requirements (@core / @edge)]
       │           │
       │           ├──▶ (Optional BA Triage: al6-5-feasibility-triage.md)
       │           │    [AL6-5: Feasibility & Blast-Radius Assessment (Size | Clarity | Layer)]
       │           │           ├──▶ BA SELF-SERVICE APPROVED (Profile A: Frontend | Profile B: Backend XS)
       │           │           │         └──▶ Enters AL5 -> AL4 (Auto-Default) -> AL3 (Auto-Default) -> AL2
       │           │           └──▶ HANDOFF TO DEVELOPER (Full ADD) ──┐
       │           │                                                  ▼
       │           ▼  (al6-to-al5-agent.md)  ◀──────────────────────┘
       │    [AL5: Zero-Trust Contracts — Zod Schemas, data-qa Maps, *.core.spec.ts & *.edge.spec.ts]
       │           │
       │           ▼  (al5-to-al4-agent.md) [Auto-Default Mode in BA Track]
       │    [AL4: Architectural Blueprint, Data Model & Orchestration]
       │           │
       │           ▼  (al4-to-al3-agent.md) [Auto-Routing Mode in BA Track]
       │    [AL3: Execution Routing & Context Pruning]
       │           │
       │           ▼  (al3-to-al2-tester-agent.md, al3-to-al2-coder-agent.md)
       │    [AL2: Ephemeral Implementation Code (TDD Loop until AL5 Specs are Green)]
       │
       └──▶ (Bugfix — ADD-Light: al7-to-al5-bug-reproducer.md)
            [AL5: Failing Core Regression Test (Loot Filter)]
                   │
                   ▼  (al3-to-al2-coder-agent.md)
            [AL2: Targeted Bugfix Implementation until Regression Test is Green]

====================================================================================================
2. QUALITY, HYGIENE & REMEDIATION GATES (Shared by Full ADD, BA Track & ADD-Light)
====================================================================================================
[AL2: Green Implementation]
       │
       ▼  (al1-5-test-trimmer.md)
[AL1-5: Test Trimming — Deduplicate Zod-covered assertions & compress @edge into it.each]
       │
       ▼  (al1-2-pr-slicer.md)
[AL1-2: Stacked PR Slicer — Pure LOC Gate (Size S <250 | Size M 250-499 | Size L >=500 Split)]
       │
       ▼  (al1-linter.md)
[AL1: AST Linting, Type-Check & One-Line Comment Gate — Run per PR slice]
       │
       ▼  (al0-reviewer.md)
[AL0: Artifact-Scoped Code Review — Run per PR slice]
       ├──▶ In-Scope / Scope-Boundary Violations ──▶ Block PR slice until fixed
       └──▶ Out-of-Scope / Legacy Debt ──▶ Append to docs/al7-intent/tech-debt-backlog.md

====================================================================================================
3. AUDIT PIPELINE FOR EXTERNAL / NON-ADD CODE (ADD-Reverse)
====================================================================================================
[Raw Git Diff + Ticket AL7 + PR Context]
       │
       ▼  (rev-al2-to-al4-al5-agent.md)
[Reconstructed AL4 & AL5: Blind Structural Decompilation]
       │
       ▼  (rev-al4-al5-to-al6-agent.md)
[Reconstructed AL6: Honest Behavioral Synthesis (@core / @edge)]
       │
       ▼  (rev-al6-5-semantic-critic-agent.md)
[Grounded Semantic Diff Audit: Claim-by-Claim Check + Repo Falsification -> Verdict]

====================================================================================================
4. DEPLOY-TIME PIPELINE (Standalone ADD-Deployment: Step-Level RBAC Orchestration)
====================================================================================================
[Approved PR + AL6/AL5/AL4 Artifacts]
       │
       ▼  (dl4-to-dl3-release-planner.md)
[DL4 -> DL3: Expand-and-Contract Runbook & Runtime RBAC Routing]
       ├──▶ GREEN-Only Runbook ──▶ AUTO-APPROVED
       └──▶ Contains YELLOW/RED ──▶ PENDING HUMAN APPROVAL
       │
       ▼  (DL2 Atomic Execution)
       ├──▶ 🟢 GREEN Agent (deploy-green.md)  ──▶ Stateless rollouts (Autonomous)
       ├──▶ 🟡 YELLOW Agent (deploy-yellow.md) ──▶ Feature Flags / Canary (Smoke Check + Flag Gate)
       └──▶ 🔴 RED Agent (deploy-red.md)      ──▶ DB Migrations / Infra (Backup + Human Approval)
```

---

## Operating Modes & Operational Pipelines

### Pipeline 1: Full ADD (New Features & Architectural Changes)
Used when introducing new domain capabilities, stateful storage, or external integrations (~20–30% of engineering tasks).

0. **AL7 → AL7-5 (`al7-5-intent-value-brief.md`, *Optional*):** For non-trivial or ambiguous feature requests, separates raw intent from its relay requester and originating business author, runs the Do-Nothing test, checks reach/success signal, and ranks alternatives by `Goal Fit × Simplicity` (with `PROVISIONAL` `XS`–`L` estimates) before spending `AL6`/`AL5`/`AL4` budget. Outputs `PROCEED (Option #X)`, `NARROW SCOPE`, `NEEDS DATA`, or `DROP / WON'T FIX`.
1. **AL7 → AL6 (`al7-to-al6-agent.md`):** Converts raw stakeholder intent into Ubiquitous Language, User Stories, and BDD Acceptance Criteria. Every scenario MUST be tagged `@core` or `@edge`.
2. **AL6 → AL5 (`al6-to-al5-agent.md`):** Generates Zod schemas, `data-qa` dictionaries, and isolated test files (`*.core.spec.ts` or standard non-`.edge.` specs for fast PR checks; `*.edge.spec.ts` for nightly regression).
3. **AL5 → AL4 (`al5-to-al4-agent.md`):** Produces the technical design blueprint (modules, state mutations, error boundaries).
4. **AL4 → AL3 → AL2:** Routes pruned context to `al3-to-al2-tester-agent.md` and `al3-to-al2-coder-agent.md` to implement code until all AL5 tests pass.
5. **Post-Processing (`AL1-5` → `AL1-2` → `AL1` → `AL0`):**
   - `AL1-5` trims redundant tests and compresses `@edge` cases via `it.each`.
   - `AL1-2` measures Pure Production LOC (excluding tests and `i18n`): keeps `Size S (< 250 LOC)` as 1 PR, evaluates slicing for `Size M (250–499 LOC)`, and enforces sequential trunk-safe Stacked PRs (`< 250 LOC` each, hidden behind preprod/disabled flags if premature) for `Size L (>= 500 LOC)` (escalating to human only if semantically unsliceable).
   - `AL1` enforces AST lint/format rules, strict TypeScript checks, and minimalist English one-line comments.
   - `AL0` runs a strict artifact-scoped review per slice and offloads out-of-scope debt to `docs/al7-intent/tech-debt-backlog.md`.

### Pipeline 1B: BA Self-Service Track (`AL6 → AL6-5 → AL5 → AL4 → AL3 → AL2 → AL0`)
Allows Business Analysts (BAs) to self-implement small, low-risk changes while preserving the full artifact chain (`AL4` and `AL3` execute automatically using conservative codebase defaults without asking the BA technical questions).

1. **AL6 → AL6-5 (`al6-5-feasibility-triage.md`):** Inspects the repository read-only and outputs explicit scores for **Size (`XS` / `S` / `M` / `L`)**, **Clarity (`HIGH` / `MEDIUM` / `LOW`)**, and **Blast Radius Layer (`FRONTEND-ONLY` / `BACKEND-TOUCH` / `STATEFUL-DB-INFRA`)**:
   - **Approved Profiles (`BA SELF-SERVICE APPROVED`):**
     - **Profile A (`FRONTEND-ONLY`):** `XS (< 125 LOC)` with `HIGH`/`MEDIUM` clarity, or `S (125–249 LOC)` with `HIGH` clarity.
     - **Profile B (`BACKEND-TOUCH` Micro-Change):** Stateless backend change strictly `XS (< 125 LOC)` with `HIGH` clarity (direct precedent in existing module/resolver).
   - **Escalation (`HANDOFF TO DEVELOPER`):** Any `STATEFUL-DB-INFRA` Red Flag, `M`/`L` size, or `LOW` clarity routes the `AL6` spec directly to an engineer in **Full ADD**.
2. **AL6-5 → AL5 → AL4 (Auto-Default) → AL3 (Auto-Default) → AL2:** On approved profiles, `al6-to-al5-agent.md` generates contracts, `al5-to-al4-agent.md` and `al4-to-al3-agent.md` automatically select conservative existing codebase patterns (locking edits to `AL6-5` `Candidate Files` without asking the BA architectural questions), and `AL2` agents implement and test the change.
3. **Quality Gates (`AL1-5` → `AL1-2` → `AL1` → `AL0`):** Verifies size thresholds, lint rules, contract fidelity, and adherence to the approved `Profile A`/`Profile B` file boundaries before human PR merge.

### Pipeline 2: ADD-Light (Bugfixes & Micro-Adjustments)
Used for deterministic bugfixes and localized behavior tweaks (~70–80% of engineering tasks). Bypasses heavy `AL6` and `AL4` ceremonies.

1. **AL7 → AL5 (`al7-to-al5-bug-reproducer.md`):** Reproduces the bug directly as a minimal, failing regression contract test in `*.core.spec.ts` (or standard non-`.edge.` spec).
2. **AL5 → AL2 (`al3-to-al2-coder-agent.md`):** Modifies implementation code until the failing regression test turns green.
3. **AL1-5 → AL1-2 → AL1 → AL0:** Optionally downgrades low-probability corner tests to `*.edge.spec.ts` during trimming (preserving coverage), verifies PR size (`Size S < 250 LOC`), runs linter, and passes scoped review against the `AL5` bug reproducer contract.

### Pipeline 3: ADD-Reverse (Auditing Non-ADD Pull Requests)
Used to audit standard PRs or legacy changes without forcing contributors to write upfront artifacts.

1. **Step 1 — Structural Decompilation (`rev-al2-to-al4-al5-agent.md`):** Reads raw `git diff` *blindly* (without viewing the ticket) to extract factual architecture changes (`Reconstructed AL4`) and actual input validation/test coverage (`Reconstructed AL5`).
2. **Step 2 — Behavioral Synthesis (`rev-al4-al5-to-al6-agent.md`):** Strips the raw diff and translates `Reconstructed AL4/AL5` into honest `@core`/`@edge` BDD scenarios (`Reconstructed AL6`).
3. **Step 3 — Grounded Semantic Diff Audit (`rev-al6-5-semantic-critic-agent.md`):** Compares every atomic claim in the original ticket (`AL7`) and PR description/stack context against `Reconstructed AL6/AL4`, verifies every candidate discrepancy against the repository (`trunk` baseline and upstream/server guards) to discard false positives, and flags only repo-verified **Omissions / Broken Promises**, **Silent Scope Creep** (routed to `tech-debt-backlog.md`), **Contract Gaps**, and **Implicit Architectural Decisions**.

### Pipeline 4: ADD-Deployment (Standalone Release & Rollout Orchestration)
Executes independently after PR merge to safely roll out changes to production environments.

1. **DL4 → DL3 (`dl4-to-dl3-release-planner.md`):** Evaluates runtime Blast Radius, builds an Expand-and-Contract runbook (`docs/dl4-release-plans/<release-id>.md`), and assigns every atomic step by runtime impact to `GREEN`, `YELLOW`, or `RED`. `GREEN`-only runbooks are `AUTO-APPROVED`; runbooks containing `YELLOW` or `RED` steps require explicit human approval before execution.
2. **DL2 Atomic Execution:**
   - `deploy-green.md` autonomously rolls out stateless steps with health checks and automatic rollback on failure.
   - `deploy-yellow.md` handles Feature Flags and canary traffic shifts after `pnpm test:all`, gating 100% production exposure behind smoke/telemetry checks and instant kill-switch rollback.
   - `deploy-red.md` executes high-risk DB migrations and infra mutations only after `pnpm test:all`, verified backup/snapshot, lock-safety check, and explicit human operator authorization.

---

## CI/CD & Test Tiering Matrix

| Execution Trigger | Test Suite Command | Quality & Review Gates | Deployment Routing |
| :--- | :--- | :--- | :--- |
| **On Pull Request** | `pnpm test:core` (`*.core.spec.ts` + all non-`.edge.` specs) | `AL1-2` Size Check + `AL1` Linter + `AL0` Scoped Review (or `ADD-Reverse` Critic) | Handed off to `ADD-Deployment` post-merge |
| **Nightly Cron (`02:00 UTC`)** | `pnpm test:all` (All `core`, standard, and `*.edge.spec.ts` suites) | Failures auto-logged to `docs/al7-intent/tech-debt-backlog.md` | None (Diagnostic) |
| **Production Release** | `pnpm test:all` (Mandatory before any `YELLOW` or `RED` step) | `dl4-to-dl3-release-planner.md` Runbook approved | `GREEN` (Auto) / `YELLOW` (Flag Gate) / `RED` (Backup + Approval) |

---

## Repository Directory Map

### 1. ADD Framework Repository (Agent Prompts & Methodology Docs)
```text
.
├── al7-5-intent-value-brief.md                     # Pre-AL6 Value Gate: Provenance, Alternatives & Scope Check
├── al7-to-al6-agent.md                      # Full ADD & BA Track: System Analyst (@core/@edge BDD)
├── al6-5-feasibility-triage.md              # BA Self-Service Gate: Feasibility & Blast-Radius Triage
├── al7-to-al5-bug-reproducer.md             # ADD-Light: Bug Reproducer (AL7 -> Failing AL5 Test)
├── al6-to-al5-agent.md                      # QA & Contract Gatekeeper (Zod, data-qa, split specs)
├── al5-to-al4-agent.md                      # Software Architect (Design Blueprint / Auto-Default)
├── al4-to-al3-agent.md                      # Context Router (Standard & Auto-Routing)
├── al3-to-al2-tester-agent.md               # TDD Implementation Tester
├── al3-to-al2-coder-agent.md                # TDD Implementation Coder
├── al1-5-test-trimmer.md                    # Post-Green Test Optimizer
├── al1-2-pr-slicer.md                       # Stacked PR Decomposer (Size S | M | L)
├── al1-linter.md                            # AST Linter, Type-Check & One-Line Comment Gate
├── al0-reviewer.md                          # Artifact-Scoped PR Reviewer (Full ADD, BA Track & Light)
├── rev-al2-to-al4-al5-agent.md              # ADD-Reverse Step 1: Blind Decompiler
├── rev-al4-al5-to-al6-agent.md              # ADD-Reverse Step 2: Behavioral Synthesizer
├── rev-al6-5-semantic-critic-agent.md       # ADD-Reverse Step 3: Grounded Semantic Diff Critic
├── dl4-to-dl3-release-planner.md            # ADD-Deployment: Release Architect & RBAC Router
├── deploy-green.md                          # ADD-Deployment: Tier 1 Autonomous Executor
├── deploy-yellow.md                         # ADD-Deployment: Tier 2 Canary / Feature Flag Executor
├── deploy-red.md                            # ADD-Deployment: Tier 3 Critical Infra / DB Executor
├── architect.md                             # Layer Architecture Reference
├── README.md                                # Repository Overview & Layer Reference
├── SYSTEM_WORKFLOW.md                       # This master specification
└── LICENSE                                  # CC BY 4.0 & MIT License Notice
```

### 2. Target Project Layout (Generated Artifacts & Ephemeral Code)
```text
target-project/
├── contracts/                               # AL5 Source of Truth (Zod, data-qa, *.core/edge.spec.ts)
├── docs/
│   ├── al7-intent/
│   │   └── tech-debt-backlog.md             # Auto-captured out-of-scope findings & nightly edge failures
│   ├── al6-requirements/                    # Approved BDD specifications
│   ├── al4-design/                          # Approved architectural blueprints
│   └── dl4-release-plans/                   # Generated step-level release runbooks
└── src/                                     # AL2 Ephemeral Implementation
```

---

## Handshake & State Verification Protocol

Every agent transition MUST emit a standardized state block (`[AL STATE CHECK]`, `[REVERSE-AL STATE CHECK]`, or `[DL STATE CHECK]`) **at the top of its output**. CI/CD pipelines and orchestrators parse these blocks to enforce layer invariants, verify test tier splits, validate PR slice sizes, and route deployment steps without human guesswork.
