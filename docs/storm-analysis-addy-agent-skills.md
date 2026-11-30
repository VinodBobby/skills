# STORM analysis: Addy Osmani's agent-skills

**Reviewed:** 2026-11-30  
**Scope:** Whether and how to adapt the public `addyosmani/agent-skills` workflows at [skills.addy.ie](https://skills.addy.ie/) for this repository's React/JavaScript application work and JavaScript/TypeScript code reviews.

## Assumptions and method

- "Incorporate" means adapt useful workflow ideas into focused, portable skills here, not install the whole upstream catalog or copy its files.
- The comparison is about fit, overlap, portability, technical coverage, and evidence. It is not a controlled benchmark of model performance.
- I reviewed the public site, the upstream `frontend-ui-engineering` and `code-review-and-quality` skill files, the current React and Angular documentation relevant to candidate guidance, and this repository's existing `product-ui`, `code-review`, and `stanford-storm` skills.
- The site landing page currently says 24 skills while the repository README says 26. Since these counts conflict and are not needed for the requested comparison, this analysis uses the individual source files rather than the catalog count.

## Perspectives and questions

### 1. Fit to our application work

**Question:** Does the upstream UI skill fill a gap beyond the existing Product UI skill?

**Finding:** There is useful engineering coverage around component composition, state ownership, loading/error/empty states, project-native verification, and framework-aware implementation. Its design-system, visual polish, responsive layout, and accessibility coverage substantially overlaps `product-ui`.

**Decision:** Add a React application behavior skill and keep `product-ui` responsible for visual design and its broader accessibility workflow. Link the skills for tasks that need both.

### 2. Review depth and routing

**Question:** Does the upstream review skill cover JavaScript frameworks deeply enough, and what does this repo already have?

**Finding:** Its most transferable review structure is the five-axis pass across correctness, readability, architecture, security, and performance, plus explicit finding severity and high-confidence evidence. The existing `code-review` skill already reviews JavaScript and TypeScript, but gives only a compact language checklist and no React or Angular-specific review route.

**Decision:** Add a dedicated JS/TS review skill with runtime/type-boundary checks and targeted React, Next.js, and Angular checks. Keep the existing general reviewer for Python and Rust, and route JavaScript-family reviews to the specialist.

### 3. Portability and version drift

**Question:** Which upstream mechanisms travel well across agents and repositories?

**Finding:** Markdown workflows, clear triggers, scoped steps, and evidence-based exit criteria are portable. The upstream catalog also includes command wrappers, bundled personas, and supplementary shared references. Those are not needed for these focused skills. React and Angular APIs evolve, so framework claims should be checked against the repository's installed version and official documentation.

**Decision:** Use plain Markdown and repo-relative skill links. Avoid requiring slash commands, subagents, a particular test runner, or tool installation. Include official framework sources as references, not fixed version assumptions.

### 4. Review quality without process overhead

**Question:** Which quality gates improve our reviews without forcing unrelated workflow steps?

**Finding:** Severity-ranked, actionable findings; tracing changed behavior through callers and tests; and allowing a clean review with zero findings are valuable. A hard change-size threshold, automatic test execution, review timing targets, mandatory cross-model panels, and upstream-specific severity labels would conflict with this repo's portable, context-sensitive workflow or existing P1/P2/P3 reporting.

**Decision:** Keep review scope explicit, require a trigger and consequence per finding, preserve the repository's severity convention, and disclose limitations. Treat large diffs as a coverage risk, not an automatic failure. Run checks only when requested or needed to prove a specific finding.

### 5. Evidence and expected benefit

**Question:** Is there comparative evaluation evidence that establishes the upstream skills as superior?

**Finding:** The sources reviewed describe workflows and quality mechanisms, not a controlled comparison against this repository's skills on its target tasks.

**Decision:** Treat the additions as a reasoned fit improvement, not a measured performance gain. A later evaluation should use fixed React feature tasks and JS/TS review diffs, the same model/tool setup, and scored correctness, missed-defect rate, unsupported-finding rate, and task completion with and without each skill.

## Source ledger

| Claim | Source | Confidence and limit |
| --- | --- | --- |
| The public catalog frames skills as phase-specific workflows with triggers and verification gates. | [Addy Osmani agent-skills](https://skills.addy.ie/) | High for the published catalog design; this does not show task-level effectiveness. |
| The upstream UI skill covers component architecture, state management, design systems, accessibility, responsiveness, and verification with project tooling. | [Upstream `frontend-ui-engineering`](https://github.com/addyosmani/agent-skills/blob/main/skills/frontend-ui-engineering/SKILL.md) | High for its documented content. Its visual and accessibility material overlaps local Product UI. |
| The upstream review skill uses five review axes, severity categories, sizing guidance, and a staged review process. | [Upstream `code-review-and-quality`](https://github.com/addyosmani/agent-skills/blob/main/skills/code-review-and-quality/SKILL.md) | High for documented content; the detailed skill is broader than JavaScript frameworks. |
| React guidance discourages Effects for derived values and event handling, and requires stable keys for list identity. | [React: You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect), [React: Rendering Lists](https://react.dev/learn/rendering-lists), and [React: Rules](https://react.dev/reference/rules) | High for the current official documentation; use docs matching the project's React version. |
| Angular review must account for reactive state, lifecycle cleanup, forms, and security boundaries. | [Angular lifecycle](https://angular.dev/guide/components/lifecycle), [signals](https://angular.dev/guide/signals), [forms](https://angular.dev/guide/forms), and [security](https://angular.dev/best-practices/security) | High for current docs; patterns depend on the installed Angular version and app conventions. |
| This repo already has visual UI design, general diff review, and a Stanford STORM research workflow. | [`product-ui`](../skills/product-ui/SKILL.md), [`code-review`](../skills/code-review/SKILL.md), and [`stanford-storm`](../skills/stanford-storm/SKILL.md) | Verified in this checkout. |

## Fit summary

| Dimension | Fit | Reason |
| --- | --- | --- |
| React/JS application behavior | Strong | Current skills lack a focused implementation route for React state, effects, data boundaries, and app flow. |
| Visual design and accessibility | Low incremental value | `product-ui` already owns these concerns. |
| JS/TS/React/Angular review | Strong | Existing generic review has limited language-specific depth and no framework review sections. |
| Portability | Strong after adaptation | The core process works as plain Markdown once host-specific commands and personas are omitted. |
| Evidence of performance gain | Unknown | No controlled comparison was found for these skills in this repository's target cases. |

## Incorporation

Added:

1. [`react-application-engineering`](../skills/react-application-engineering/SKILL.md), focused on React/Next.js application behavior, state and data ownership, async correctness, project-native implementation, and verification. `product-ui` remains the route for visual and accessibility-heavy work.
2. [`javascript-typescript-code-review`](../skills/javascript-typescript-code-review/SKILL.md), covering JavaScript/TypeScript runtime boundaries and targeted React, Next.js, and Angular review checks with evidence-based P1/P2/P3 findings.
3. Routing language in the general `code-review` skill and this repository's README to prevent competing review routes.

The implementation adapts the upstream workflow shape and evidence standards. It does not copy the upstream skill text, add its command system, impose a line-count cutoff, or claim benchmarked gains.

## Gaps

- No controlled skill-on/skill-off evaluation was run.
- Framework-specific checks are review prompts; they do not replace tests, runtime inspection, or version-specific official documentation.
- The upstream catalog count discrepancy (24 on the landing page versus 26 in the repository README) is not resolved here because it does not affect the selected skill files.
