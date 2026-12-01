---
name: code-review
description: Review Python and Rust snippets, changed code, diffs, branches, pull requests, and working trees for actionable correctness, security, and regression issues against the request and repository conventions. For .NET/C# reviews, use dotnet-design-review; for JavaScript, TypeScript, React, Next.js, or Angular reviews, use javascript-typescript-code-review. Use python-library-review for whole-package health or release-readiness audits.
---

# Purpose

Find defects introduced by a code change and report evidence the author can verify.

# Workflow

## Set the review scope

Use the base revision, branch, pull request, or files named by the user. If the comparison point is unclear and changes outside the requested scope could affect the result, ask before reviewing. Read the repository's applicable agent instructions, coding standards, and relevant specification. Treat repository conventions as authoritative.

## Trace changed behavior

Inspect the full diff and enough surrounding code to follow inputs, callers, outputs, and failure paths. Check whether the implementation preserves existing behavior.

When an originating issue, ticket, or specification is available, compare the change with it: requirements that are missing or only partly met, behavior that was not requested, and acceptance criteria without a matching test. Report spec gaps as findings with the requirement quoted; skip this check when no spec exists. Inspect relevant tests and project configuration when they clarify expected behavior. Focus on issues the change introduces; skip unrelated pre-existing problems.

For JavaScript and TypeScript, including React, Next.js, and Angular, use [javascript-typescript-code-review](../javascript-typescript-code-review/SKILL.md) for the dedicated runtime and framework review checks.

For C# and .NET, including ASP.NET Core, use [dotnet-design-review](../dotnet-design-review/SKILL.md) for the dedicated language, framework, and design checks.

Apply language-specific checks where they matter:

- **Python:** distinguish required dictionary keys from optional keys and falsey values; use direct indexing or explicit boundary validation only when the contract requires a key, and reserve `.get()` for optional values with safe defaults. Check mutable defaults and class state, broad or swallowed exceptions, resource cleanup, async boundaries, and subprocess or path handling. When operator dunders change, check unsupported operands against `NotImplemented`/reflected dispatch and check augmented-assignment return behavior against the type's contract. Check for ignored side-effect list comprehensions and overly complex comprehensions; prefer loops or simpler expressions when they make intent clearer, but report unused allocation only when its performance cost is concrete. Consider inline imports, retaining them when they intentionally defer optional or heavy dependencies or avoid cycles; report them only when they hide a real dependency/import-order problem, create material import-time cost, or violate project policy. Treat explanatory comments and `else` blocks after `return`, `break`, or `continue` as style unless they obscure behavior or conflict with repository conventions. For package changes, inspect public API compatibility and supported Python versions.
- **Rust:** check error propagation, panic paths such as `unwrap` on fallible input, ownership and lifetime assumptions, `unsafe` invariants, concurrency and lock behavior, feature flags, and trait or type constraints.
- **Across languages:** check API compatibility, authorization and validation boundaries, resource limits, concurrency, and failure recovery when relevant to the diff.

Use judgment. Do not report a pattern merely because it appears on a checklist. Confirm its behavior and user impact in context. Treat style preferences as findings only when the repository requires them or they cause a concrete defect.

## Validate each finding

For every candidate issue, confirm that the changed lines cause it and identify a realistic trigger and consequence. Check whether nearby validation, callers, tests, or documented conventions already address it. Exclude speculative risks and issues caught by tooling unless they point to a real behavior problem.

Do not modify code during a review. Run checks only when the user requests them or when a specific result is needed to establish a finding.

# Report

Put actionable findings first. For each, include a severity, a concise title, a precise file and line, the condition that triggers it, and its effect. Use the repository's severity scheme when it has one; otherwise use P1 for serious functional or security failures, P2 for ordinary defects, and P3 for limited impact.

If you find no actionable issues, say so and summarize the scope reviewed. State any meaningful limit, such as missing source context or unavailable runtime checks. Keep findings separate from optional suggestions.
