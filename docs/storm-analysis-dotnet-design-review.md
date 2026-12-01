# STORM analysis: .NET design and code review skill

**Reviewed:** 2026-11-30  
**Scope:** Whether and how to add a portable skill for designing, implementing, and reviewing .NET/C# and ASP.NET Core code in this repository.

## Assumptions and method

- "Incorporate" means adapt useful patterns into one focused skill here, not mirror a large external plugin or copy its skill text.
- ".NET Core" is treated as the user's .NET/C# work, including ASP.NET Core. The skill detects the actual target framework so advice also fits older .NET Core and .NET Framework projects.
- The comparison evaluates workflow fit, technical grounding, review evidence, portability, and scope. It is not a controlled benchmark of model performance.
- I reviewed this repository's design and review skills, Microsoft's .NET guidance, the official `dotnet/skills` catalog, and the .NET runtime's repository-specific review skill. I also sampled a broad community .NET skills catalog to understand the full-suite approach.

## Perspectives and questions

### 1. C# standards and enforcement

**Question:** Should this skill impose a universal style guide, or make project conventions and tooling the standard?

**Finding:** Microsoft's C# conventions are published as guidance for documentation samples, with different performance constraints in the runtime and compiler. Microsoft recommends using analyzers and `.editorconfig` to configure rules for a particular team and codebase.

**Decision:** Inspect the actual target framework, language version, nullable settings, analyzers, and `.editorconfig` first. Use current C# features only when the project supports them. Treat local diagnostics as stronger evidence than generic style preferences.

### 2. Architecture and maintainability

**Question:** Is Clean Architecture or DDD the default design for exemplary .NET code?

**Finding:** Microsoft documents layered and Clean Architecture as useful options for organizing applications, and its DI guidance recommends small, factored services and discourages unnecessary static state and direct construction of dependencies. These are design tools, not a reason to add layers or abstractions to every project.

**Decision:** Choose boundaries from the system's actual responsibilities, dependencies, deployment needs, and change pressure. Keep the skill's default on clear ownership and the simplest sound design; use larger patterns only when a real requirement supports them.

### 3. Runtime, web, and data behavior

**Question:** Which .NET concerns matter enough to be first-class review prompts?

**Finding:** ASP.NET Core guidance calls out blocking asynchronous work and thread-pool pressure. ASP.NET Core's security guidance separates authentication from authorization and covers input/output risks, CSRF, CORS, and secrets. EF Core guidance emphasizes query shape, result bounds, loading strategy, and async I/O.

**Decision:** Include these as conditional checks only when the changed code touches the relevant path. Avoid blanket performance claims or treating a possible pattern as a defect without a concrete trigger and effect.

### 4. Review accuracy and actionable findings

**Question:** What review process transfers from a large .NET repository to application code?

**Finding:** The `dotnet/runtime` review workflow reads changed code in context, traces callers, applies path-specific conventions, validates concrete findings, and separates useful findings from noise. Its API approval gates and repository instructions are specific to the runtime project and do not transfer to a general application skill.

**Decision:** Adapt diff-plus-context analysis, project-specific rules, finding validation, and concise severity-ranked reporting. Do not import runtime-only approval procedures or require hidden tooling.

### 5. Skill scope and portability

**Question:** Should this repository copy an existing .NET skill library, or build a narrow local workflow?

**Finding:** The official `dotnet/skills` project organizes .NET capabilities as separate plugins and task-specific skills, with routes for C#, ASP.NET Core, data access, diagnostics, and other domains. The community `wshaddix/dotnet-skills` catalog describes a much larger suite of 167 skills and 16 specialist agents. Those approaches provide breadth but introduce multiple packages, agents, and host-specific setup beyond this repo's portable Markdown skill format.

**Decision:** Borrow task and framework detection from the official catalog, but create a single local skill for .NET design, implementation, and review. Keep it host-neutral, self-contained, and focused on common C#/.NET decisions; link authoritative docs for deeper or version-sensitive topics.

### 6. Evidence of benefit

**Question:** Does the research establish that one of these skills produces better .NET code or catches more defects?

**Finding:** The reviewed sources describe their instructions and technical rules. They do not provide a controlled, comparable evaluation on this repository's .NET design and review tasks.

**Decision:** Treat the new skill as a reasoned workflow improvement, not a measured gain. A later evaluation could compare representative design tasks and seeded review diffs with and without the skill, scoring correctness, missed defects, unsupported findings, and task completion.

## Compared patterns

| Pattern | Strength | Limitation for this repository | Decision |
| --- | --- | --- | --- |
| Official [`dotnet/skills`](https://github.com/dotnet/skills) catalog | Current, modular routing across C#, ASP.NET Core, data, diagnostics, testing, and other .NET tasks. | A plugin ecosystem with many packages and host-specific installation; broader than one local skill. | Adopt task and target-version detection, not the catalog packaging. |
| [`dotnet/runtime` code-review skill](https://github.com/dotnet/dotnet/blob/main/src/runtime/.github/skills/code-review/SKILL.md) | Reviews the whole change in codebase context, checks callers, applies relevant conventions, and validates findings. | Includes runtime-specific API gates, instructions, and review machinery that application repositories do not share. | Adopt contextual review and evidence discipline; omit runtime-only rules. |
| [`wshaddix/dotnet-skills`](https://github.com/wshaddix/dotnet-skills) community suite | Broad coverage through many skills and specialist agents, including C#, architecture, ASP.NET Core, EF Core, security, and reviews. | A large Claude Code-oriented suite adds more activation and host setup than this repository needs; its breadth is not comparative evidence of quality. | Use as a coverage reference, not a whole-suite import. |
| Local focused .NET skill | Keeps authoring and review guidance in the existing portable Agent Skills format, with local routes from the review skills. | Does not replace focused specialists for advanced framework areas. | Best fit: one cross-cutting skill with conditional checks and official references. |

## Source ledger

| Claim | Source | Confidence and limit |
| --- | --- | --- |
| Microsoft's C# convention is guidance for its samples; project teams can tailor conventions and enforce them with analyzers and `.editorconfig`. | [C# coding conventions](https://learn.microsoft.com/dotnet/csharp/fundamentals/coding-style/coding-conventions) | High for the published guidance; it does not define every team's production style. |
| .NET analyzers cover quality and design topics, and projects configure severity and analysis scope. | [.NET code analysis](https://learn.microsoft.com/dotnet/fundamentals/code-analysis/overview) | High for current SDK analyzer behavior; it varies by SDK, target, and project settings. |
| DI services should be small and factored; direct construction and excessive dependencies can signal design friction. | [.NET dependency injection guidelines](https://learn.microsoft.com/dotnet/core/extensions/dependency-injection/guidelines) | High for Microsoft's guidance; inspect the application host and established patterns. |
| Layering and Clean Architecture are documented approaches for complex applications, not universal requirements. | [Common web application architectures](https://learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures) | High for the described architecture choices; applicability depends on the application. |
| Blocking async work can cause thread-pool pressure; security and data-access risks are framework- and path-specific. | [ASP.NET Core best practices](https://learn.microsoft.com/aspnet/core/fundamentals/best-practices), [ASP.NET Core security](https://learn.microsoft.com/aspnet/core/security/), and [EF Core efficient querying](https://learn.microsoft.com/ef/core/performance/efficient-querying) | High for documented practices; consult docs matching the project's framework and package versions. |
| The official .NET skill catalog routes by domain and exposes focused capabilities rather than prescribing one monolithic skill. | [dotnet/skills](https://github.com/dotnet/skills) | High for its published organization; it is a separate plugin ecosystem and not an effectiveness benchmark. |
| The .NET runtime review workflow uses surrounding code, callers, and project-specific instructions to ground findings. | [dotnet/runtime code-review skill](https://github.com/dotnet/dotnet/blob/main/src/runtime/.github/skills/code-review/SKILL.md) | High for its documented workflow; repository-specific API and review gates are not portable. |
| A community .NET skills catalog offers wide coverage via many skills and specialist agents. | [wshaddix/dotnet-skills](https://github.com/wshaddix/dotnet-skills) | High for the README's catalog description; counts and content can change, and no controlled quality comparison was found. |
| This repository already separates language-neutral system/codebase design from Python/Rust and JavaScript/TypeScript review. | [`system-design`](../skills/system-design/SKILL.md), [`codebase-design`](../skills/codebase-design/SKILL.md), [`code-review`](../skills/code-review/SKILL.md), and [`javascript-typescript-code-review`](../skills/javascript-typescript-code-review/SKILL.md) | Verified in this checkout. |

## Fit summary

| Dimension | Fit | Reason |
| --- | --- | --- |
| C# and .NET implementation | Strong | Adds framework- and version-aware design guidance where the repo has no .NET specialist. |
| Focused code review | Strong | Combines changed-code context, runtime and framework checks, and evidence-ranked findings. |
| Architectural scope | Strong after limits | Covers common design decisions but defers broad system architecture and existing-codebase structure to local design skills. |
| Portability | Strong | Uses plain Markdown, repository files, and official documentation without requiring a particular host or agent setup. |
| Evidence of improved outcomes | Unknown | No comparable skill-on/skill-off evaluation was available. |

## Incorporation

Added [`dotnet-design-review`](../skills/dotnet-design-review/SKILL.md), a single portable workflow for .NET design, implementation, refactoring, and code review. It adapts the official catalog's task/version awareness and the runtime review skill's evidence discipline, while following Microsoft's project-configured conventions and avoiding architecture mandates.

The general review skill and JavaScript/TypeScript review skill route .NET work to this specialist. The README indexes the skill and this analysis.

## Gaps

- No controlled task evaluation was run, so improved review recall or code quality is unmeasured.
- The skill offers conditional prompts, not complete specialist coverage for areas such as Native AOT, MAUI, Aspire, Blazor, advanced EF Core, and cryptography. Use focused official guidance for those tasks.
- Framework APIs and security guidance change. Confirm version-sensitive advice against the project's target and current Microsoft documentation.
