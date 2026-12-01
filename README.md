# Artifact-Driven Development (ADD)

**Artifact-Driven Development (ADD)** is a deterministic, contract-first meta-architecture that maps a strict **Artifact Layers (`AL7 -> AL0`)** model and a decoupled **Deployment Layers (`DL4 -> DL2`)** model onto an AI-driven software engineering workflow. ADD eliminates LLM abstraction drift ("context collapse") and PR scope creep by enforcing strict top-down encapsulation of artifacts and least-privilege automation.

In the ADD paradigm, source code (`AL2`) ceases to be the Source of Truth and becomes an ephemeral implementation artifact generated to satisfy machine-verifiable contracts (`AL5`). The human engineer acts as a **Meta-Orchestrator**, focusing on requirements (`AL6`), deterministic black-box contracts (`AL5`), architectural blueprints (`AL4`), and high-risk release gates (`DL`).

> For the complete end-to-end architecture diagram, CI/CD test tiering matrix (`Core-by-Default`), and agent directory map, see **[`SYSTEM_WORKFLOW.md`](./SYSTEM_WORKFLOW.md)**.

**Reference Stack Policy:** Agent prompts use **TypeScript, Zod, ESLint, and `pnpm` (`test:core` / `test:all`)** as a concrete reference stack. When adopting ADD in another stack, substitute your project's runtime schema validator (e.g., Ajv, Valibot, Pydantic), test runner commands, and static linters while preserving the layer boundaries.

---

## Four Independent Operational Pipelines

1. **Full ADD (`AL7 -> AL0`):** End-to-end feature development from raw stakeholder intent through BDD requirements (`@core` / `@edge`), Zod/test contracts, technical blueprints, TDD implementation, and post-green quality gates.
2. **ADD-Light (`AL7 -> AL5 -> AL2 -> AL0`):** Fast-track workflow for deterministic bugfixes. Bypasses `AL6` and `AL4` ceremonies by reproducing the defect directly as a failing regression test (`al7-to-al5-bug-reproducer.md`).
3. **ADD-Reverse (`AL2 -> AL4/AL5 -> AL6 -> Critic`):** Blind structural decompilation and semantic diff auditing for external or legacy Pull Requests without requiring upfront ADD artifacts.
4. **ADD-Deployment (`DL4 -> DL3 -> DL2`):** Standalone release orchestration that decomposes rollouts via Expand-and-Contract and routes atomic steps by runtime blast radius (`GREEN` autonomous, `YELLOW` canary/feature flag gate, `RED` stateful/infra with backup and human approval).

---

## Framework: ADD Artifact Layers (`AL7 -> AL0`)

In **Full ADD**, task refinement flows strictly top-down (`AL7 -> AL0`). Skipping layers is prohibited (except in **ADD-Light**, which routes `AL7 -> AL5` directly):

- **AL7 (Intent):** Abstract stakeholder business intent, tickets, or bug reports. *(Format: Unstructured text, issue logs).*
- **AL6 (Requirements):** Formalized User Stories, Ubiquitous Language, and BDD Acceptance Criteria tagged `@core` or `@edge`. *(Actor: `al7-to-al6-agent.md`).*
- **AL5 (Contracts):** Zero-trust boundaries. Machine-verifiable Zod schemas, `data-qa` UI dictionaries, OpenAPI specs, and split test suites (`*.core.spec.ts` / non-`.edge.` specs vs. `*.edge.spec.ts`). *(Actors: `al6-to-al5-agent.md`, `al7-to-al5-bug-reproducer.md`).*
- **AL4 (Design):** Architectural blueprints, module boundaries, database schemas, workflow pipelines, and error boundaries (`SpecDD`). *(Actor: `al5-to-al4-agent.md`).*
- **AL3 (Context):** Layer-isolated execution prompts aggregating pruned upper-level artifacts for implementation. *(Actor: `al4-to-al3-agent.md`).*
- **AL2 (Implementation):** Ephemeral source code, database migrations, and unit tests built via TDD to satisfy `AL5` contracts. *(Actors: `al3-to-al2-tester-agent.md`, `al3-to-al2-coder-agent.md`).*
- **AL1-5 (Test Trimming):** Post-green test optimization—deduplicating schema-covered assertions and compressing `@edge` cases via `it.each`. *(Actor: `al1-5-test-trimmer.md`).*
- **AL1-2 (PR Slicing):** Stacked PR decomposition enforcing reviewable diff sizes (`Size S <250`, `Size M 250–499`, `Size L >=500` pure LOC) and trunk-safe feature flagging. *(Actor: `al1-2-pr-slicer.md`).*
- **AL1 (Static Hygiene):** AST linting, formatting, strict TypeScript checks, and minimalist English one-line comment enforcement. *(Actor: `al1-linter.md`).*
- **AL0 (Review):** Artifact-scoped pre-merge review blocking In-Scope defects while logging Out-of-Scope debt to `docs/al7-intent/tech-debt-backlog.md`. *(Actor: `al0-reviewer.md`).*

---

## License Notice

*The ADD methodology text, documentation, and architecture diagrams are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code snippets and agent prompt templates are licensed under the MIT License.*
