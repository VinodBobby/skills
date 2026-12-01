---
name: javascript-typescript-code-review
description: Review JavaScript and TypeScript changes, including React, Next.js, and Angular applications, for introduced correctness, security, runtime, accessibility, and regression defects. Use for diffs, pull requests, branches, and working trees; use dotnet-design-review for .NET/C# and code-review for Python or Rust; use python-library-review for whole-package Python audits.
---

# JavaScript and TypeScript Code Review

## Purpose

Find high-confidence defects introduced by a JavaScript or TypeScript change and report each with enough evidence for the author to reproduce and fix it.

## Review workflow

1. **Set scope and intent.** Identify the base and changed revision, read the task or specification if supplied, and inspect the repository's instructions, framework version, scripts, and conventions. Ask for a comparison point only when the requested review cannot be scoped safely from the provided context.
2. **Trace the changed behavior.** Read the whole diff and enough callers, types, tests, and runtime configuration to follow data from its source through validation, async work, state updates, rendering, and side effects. Separate pre-existing issues from regressions.
3. **Review relevant axes.** Check correctness, readability, module boundaries, security, and performance. Apply only the framework checks that match changed files and behavior. Treat checklists as prompts to investigate, not proof of a defect.
4. **Verify candidate findings.** For each issue, name a realistic trigger and user or system consequence. Check guards, callers, tests, and framework behavior that might rule it out. Do not report speculative risk, a style preference, or a pattern that has no demonstrated impact.
5. **Report defects first.** For every actionable finding include a severity, concise title, changed file and line, triggering condition, consequence, and a focused remedy. Use the repository's severity scheme; otherwise use P1 for serious failures, P2 for ordinary defects, and P3 for limited impact. Keep optional suggestions separate. Zero findings is a valid result.

## JavaScript and TypeScript checks

- Check runtime behavior as well as declared types: untrusted JSON, form values, URL parameters, storage, and network responses need validation at the boundary when the contract requires it.
- Follow null, undefined, missing, empty, and falsy values through the code. Check narrowing, unsafe assertions, `any`, coercion, defaulting, and serialization when they can change behavior.
- Trace async errors, cancellation and cleanup, stale responses, duplicate submissions, unhandled promises, and concurrent updates. Check resource cleanup and shared mutation where relevant.
- Review public exports and module boundaries for compatibility, circular imports, browser/server runtime mismatches, and accidental exposure of server-only values.
- Report type looseness or complexity only when it masks an invariant, changes runtime behavior, or violates a project rule.

## React and Next.js checks

- Check that Hooks are called consistently and that rendering does not mutate existing data or perform side effects.
- Check derived state and Effects for stale values, extra update loops, missing cleanup, incorrect dependencies, or races. Effects are for synchronization with external systems; do not flag their presence alone.
- Check list identity where reordering or changing data can attach state or user input to the wrong item.
- Follow event handlers, controlled inputs, and async state transitions through loading, error, retry, and success behavior.
- In server-rendered applications, check server/client boundaries, hydration assumptions, and browser-only APIs. Verify that secrets and privileged server data are not shipped to client code.
- Check unsafe HTML rendering, event handlers, URL construction, and rendered user-controlled values for concrete injection or navigation issues.

## Angular checks

- Follow template bindings and event handlers into component state and services. Check that reactive state updates propagate under the project's Angular version and change-detection conventions.
- Check subscriptions, timers, and external listeners for cleanup on component or service destruction; account for the project's established async pipe or lifecycle interop patterns.
- Inspect forms for validators, disabled/submitting state, error display, and server-side validation assumptions that can affect the user flow.
- Treat user-controlled content as untrusted. Review dynamic template construction, sanitizer bypasses, direct DOM access, and URL/resource bindings for an exploitable path.
- Check list tracking and conditional rendering when identity or state can be lost as data changes.

## UI and test evidence

- For changed interactive behavior, check semantic controls, accessible names, keyboard interaction, visible focus, and status/error announcements where the defect affects users.
- Read tests as evidence of intended behavior, then check whether they cover the changed branch and a realistic edge case. Do not infer that code is correct from test presence alone.
- Run project checks only when the user requested verification or when a specific result is needed to establish a finding. State which revision and checks were actually reviewed; do not claim unrun checks passed.
- Large or cross-cutting diffs can hide defects. If their size prevents a complete high-confidence review, state the coverage limit and suggest a focused split rather than treating a line count as an automatic rejection.

## Review guardrails

- Do not edit code during a review.
- Do not create a finding merely to fill a report or satisfy a checklist.
- Do not block a change for personal style preferences when it improves code health and follows project conventions.
- Keep optional improvement ideas distinct from merge-blocking defects.

## References

Use documentation for the version installed in the project when behavior is version-sensitive.

- [React: Rules of React](https://react.dev/reference/rules)
- [React: You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [Angular: Component lifecycle](https://angular.dev/guide/components/lifecycle)
- [Angular: Signals](https://angular.dev/guide/signals)
- [Angular: Forms](https://angular.dev/guide/forms)
- [Angular: Security best practices](https://angular.dev/best-practices/security)
