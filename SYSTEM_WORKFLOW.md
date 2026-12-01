# Artifact-Driven Development (ADD) — Master System Workflow

**Artifact-Driven Development (ADD)** is a deterministic, contract-first engineering methodology designed to eliminate LLM abstraction drift, prevent PR scope creep, and enforce least-privilege automation from initial idea to production rollout.

## Core Principles

1. **Specifications Are Truth; Code Is Ephemeral:** Business requirements (`AL6`), machine-verifiable boundaries (`AL5`), and architectural blueprints (`AL4`) are the permanent source of truth. Implementation code (`AL2`) is an expendable artifact generated to satisfy contracts.
2. **Context Pruning & Layer Isolation:** Agents operate strictly within their designated Artifact Layer (`AL` or `DL`). Downstream agents never guess upstream intent; upstream analysts never leak technical implementation details.
3. **Contract Tiering (`@core` vs `@edge`):** Verification is split into fast PR gates (`*.core.spec.ts`) and exhaustive nightly regressions (`*.edge.spec.ts`).
4. **Reviewable Diff Hygiene (`AL1.2`):** Oversized working changes are sliced post-implementation into trunk-safe, feature-flagged Stacked PRs (`< 250` pure LOC per slice) to minimize human reviewer fatigue.
5. **Principle of Least Privilege (RBAC):** Deployment agents are segmented by blast radius (`GREEN`, `YELLOW`, `RED`). No agent holds infrastructure or database permissions unnecessary for its step.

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
       ▼  (al1.5-test-trimmer.md)
[AL1.5: Test Trimming — Deduplicate Zod-covered assertions & compress @edge into it.each]
       │
       ▼  (al1-2-pr-slicer.md)
[AL1.2: Stacked PR Slicer — Pure LOC Gate (<250 Green | 250-499 Evaluate | >=500 Mandatory Split)]
       │
       ▼  (al1-linter.md)
[AL1: AST Linting & Formatting Gate — Run per PR slice]
       │
       ▼  (al0-reviewer.md)
[AL0: Artifact-Scoped Code Review — Run per PR slice]
       ├──▶ In-Scope Violations ──▶ Block PR slice until fixed
       └──▶ Out-of-Scope / Legacy Debt ──▶ Append to docs/al7-intent/tech-debt-backlog.md

====================================================================================================
3. DEPLOY-TIME PIPELINE (Step-Level RBAC Orchestration)
====================================================================================================
[Approved PR + AL6/AL5/AL4 Artifacts]
       │
       ▼  (dl4-release-planner.md)
[DL4 -> DL3: Expand-and-Contract Runbook & Step-Level RBAC Routing]
       │
       ▼  (DL2 Atomic Execution)
       ├──▶ 🟢 GREEN Agent (deploy-green.md)  ──▶ Stateless rollouts (100% Autonomous)
       ├──▶ 🟡 YELLOW Agent (deploy-yellow.md) ──▶ Feature Flags / Canary (Smoke Check + Flag Gate)
       └──▶ 🔴 RED Agent (deploy-red.md)      ──▶ DB Migrations / Infra (Mandatory Backup + Approval)
```

---

## Operating Modes & Workflows

### Mode 1: Full ADD (New Features & Architectural Changes)
Used when introducing new domain capabilities, stateful storage, or external integrations (~20–30% of engineering tasks).

1. **AL7 $\to$ AL6 (`al7-to-al6-agent.md`):** Converts raw stakeholder intent into Ubiquitous Language, User Stories, and BDD Acceptance Criteria. Every scenario MUST be tagged `@core` or `@edge`.
2. **AL6 $\to$ AL5 (`al6-to-al5-agent.md`):** Generates Zod schemas, `data-qa` dictionaries, and isolated test files (`*.core.spec.ts` for fast PR checks; `*.edge.spec.ts` for nightly regression).
3. **AL5 $\to$ AL4 (`al5-to-al4-agent.md`):** Produces the technical design blueprint (modules, state mutations, error boundaries).
4. **AL4 $\to$ AL3 $\to$ AL2:** Routes pruned context to `al3-to-al2-tester-agent.md` and `al3-to-al2-coder-agent.md` to implement code until all AL5 tests pass.
5. **Post-Processing (`AL1.5` $\to$ `AL1.2` $\to$ `AL1` $\to$ `AL0`):**
   - `AL1.5` trims redundant tests.
   - `AL1.2` measures Pure Production LOC (excluding tests and `i18n`): keeps `< 250` LOC as 1 PR, evaluates slicing for `250–499` LOC, and enforces sequential trunk-safe Stacked PRs (`< 250` LOC each, hidden behind preprod/disabled flags if premature) for `>= 500` LOC (escalating to human only if semantically unsliceable).
   - `AL1` enforces AST lint/format rules and `AL0` runs a strict scope-bounded review per slice.

### Mode 2: ADD-Light (Bugfixes & Micro-Adjustments)
Used for deterministic bugfixes and localized behavior tweaks (~70–80% of engineering tasks). Bypasses heavy `AL6` and `AL4` ceremonies.

1. **AL7 $\to$ AL5 (Triggered Bugfix):** Reproduce the bug directly as a failing contract test in `*.core.spec.ts` (Loot Filter).
2. **AL5 $\to$ AL2:** Modify implementation code until the failing test turns green.
3. **AL1.5 $\to$ AL1.2 $\to$ AL1 $\to$ AL0:** Optionally downgrade low-probability corner tests to `*.edge.spec.ts` during trimming, verify single-PR size (`< 250` LOC), run linter, and merge via fast-track `GREEN` deployment.

### Mode 3: Reverse-ADD (Auditing Non-ADD Pull Requests)
Used to audit standard PRs or legacy changes without forcing contributors to write upfront artifacts.

1. **Step 1 — Structural Decompilation (`rev-al2-to-al4-al5-agent.md`):** Reads raw `git diff` *blindly* (without viewing the ticket) to extract factual architecture changes (`Reconstructed AL4`) and actual input validation/test coverage (`Reconstructed AL5`).
2. **Step 2 — Behavioral Synthesis (`rev-al4-al5-to-al6-agent.md`):** Strips the raw diff and translates `Reconstructed AL4/AL5` into honest `@core`/`@edge` BDD scenarios (`Reconstructed AL6`).
3. **Step 3 — Semantic Diff Audit (`rev-al6-5-semantic-critic-agent.md`):** Compares the original ticket (`AL7`) against `Reconstructed AL6/AL4`, flagging **Omissions**, **Silent Scope Creep** (routed to `tech-debt-backlog.md`), **Contract Gaps**, and **Implicit Architectural Decisions**.

---

## CI/CD & Test Tiering Matrix

| Execution Trigger | Test Suite Command | Quality & Review Gates | Deployment Routing |
| :--- | :--- | :--- | :--- |
| **On Pull Request** | `pnpm test:core` (`*.core.spec.ts`) | `AL1.2` Size Check + `AL1` Linter + `AL0` Scoped Review (or `Reverse-ADD` Critic) | `DL4` generates Runbook; `GREEN` steps execute automatically |
| **Nightly Cron (`02:00 UTC`)** | `pnpm test:all` (`*.core.spec.ts` + `*.edge.spec.ts`) | Failures auto-logged to `docs/al7-intent/tech-debt-backlog.md` | None (Diagnostic)
