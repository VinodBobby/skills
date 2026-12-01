---
name: dotnet-design-review
description: Design, implement, refactor, and review C#/.NET applications, libraries, and ASP.NET Core changes for maintainability, correctness, security, and reliability. Use for .NET architecture decisions and code changes or focused diff and pull request reviews; follow the project's target framework and language version.
---

# .NET Design and Review

Produce .NET code that fits the application's needs and the repository's conventions. For reviews, find high-confidence defects introduced by the change and report evidence the author can verify.

## Establish the project context

1. Identify the task as design, implementation/refactoring, review, or a requested combination. Keep a review read-only unless the user also asks for fixes.
2. Read the applicable `AGENTS.md`, `Directory.Build.*`, `global.json`, `.editorconfig`, solution and project files, and nearby tests or code. Determine the target framework moniker, SDK, C# version, nullable settings, analyzers, package versions, application type, and established patterns from the files that matter.
3. Follow the target framework and repository policy. Do not assume a current API is available to an older .NET Core or .NET Framework target. Use version-matched official documentation when behavior is version-sensitive.
4. If no project context is available, state the assumptions behind the advice and avoid claiming that it compiles for a specific target.

## Design and implementation

1. State the behavior, constraints, and boundary that the change must support. For structural changes, trace current callers, dependencies, data ownership, and failure behavior before proposing a shape.
2. Prefer the smallest design that gives each responsibility a clear owner and keeps callers' contracts understandable. Compare alternatives only when they lead to materially different costs or boundaries.
3. Match existing layering and dependency direction. Use interfaces, repositories, CQRS, DDD, or Clean Architecture only when the codebase's actual complexity and requirements justify them; do not introduce a pattern to satisfy a checklist.
4. Implement against local conventions and supported language features. Preserve nullability and public API contracts. For reusable libraries, consider source and binary compatibility and the supported target frameworks.
5. Apply only the checks that fit the changed code:
   - **C# correctness:** preserve invariants, define null and error behavior, handle only exceptions the code can recover from, and keep mutable state and ownership explicit.
   - **Async and concurrency:** use asynchronous APIs for I/O when available; do not block on tasks with `.Result` or `.Wait()`. Propagate cancellation where the caller can cancel work. Check shared state, disposal, ordering, and duplicate execution when concurrency is involved.
   - **Dependency injection:** follow the host's service lifetimes and ownership. Check that singleton services do not capture scoped state and that services are not created manually when the application is responsible for their lifecycle.
   - **ASP.NET Core:** trace request binding and validation, authentication versus authorization, error responses, and output handling at the relevant boundaries. Check middleware ordering, CSRF, CORS, and secret handling only when the change touches those concerns.
   - **Entity Framework Core:** inspect query shape, result bounds, projection, tracking, related-data loading, transactions, and async I/O when they affect the change. Treat performance concerns as findings only when the query or workload provides concrete evidence.
   - **Quality tooling:** honor `.editorconfig`, nullable warnings, analyzers, and build policy. Prefer the repository's configured rules over generic style preferences.
6. Check the behavior with the project's existing tests or checks only when requested or when a specific result is needed to establish correctness. Report what was actually run; do not imply an unrun check passed.

For broad system architecture, use [system-design](../system-design/SKILL.md). For structural changes in an existing codebase, [codebase-design](../codebase-design/SKILL.md) can complement these .NET-specific decisions.

## Code review

1. Set the review scope from the requested files, base revision, branch, or pull request. Read the task or specification when supplied. Ask for a comparison point only when the requested review cannot otherwise be scoped reliably.
2. Read the whole supplied change or diff and enough surrounding code to follow behavior through callers, inputs, outputs, configuration, failures, and relevant tests. Form an independent view of the change before using its description to check intent. Separate new defects from pre-existing issues.
3. Inspect applicable project rules and use only the .NET checks that fit the changed paths and behavior. Check correctness, API compatibility, security, concurrency, resource lifetime, and performance where relevant. Treat checklists as prompts to investigate, not proof that a defect exists.
4. Validate each candidate finding against changed lines and surrounding code. Confirm a realistic trigger and consequence; check whether a caller, framework guarantee, or test makes the concern unreachable. Do not report speculation, style preference, or a formatting issue owned by a configured tool as a defect.
5. Do not edit code during a review. Do not run checks unless requested or a specific result is needed to establish a finding.

## Review output

Put actionable findings first. For each finding, include a severity, concise title, precise changed file and line, trigger, consequence, and focused remedy. Use the repository's severity scheme; otherwise use P1 for serious functional or security failures, P2 for ordinary defects, and P3 for limited impact. Keep optional suggestions separate.

If there are no actionable findings, say so and summarize the scope reviewed. State meaningful limits, such as unavailable project context or checks not run. Do not invent findings to fill a report.

## References

Use documentation matching the project's target framework and package versions.

- [C# coding conventions](https://learn.microsoft.com/dotnet/csharp/fundamentals/coding-style/coding-conventions)
- [.NET code analysis](https://learn.microsoft.com/dotnet/fundamentals/code-analysis/overview)
- [.NET dependency injection guidelines](https://learn.microsoft.com/dotnet/core/extensions/dependency-injection/guidelines)
- [.NET application architectures](https://learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)
- [ASP.NET Core best practices](https://learn.microsoft.com/aspnet/core/fundamentals/best-practices)
- [ASP.NET Core security](https://learn.microsoft.com/aspnet/core/security/)
- [EF Core efficient querying](https://learn.microsoft.com/ef/core/performance/efficient-querying)
