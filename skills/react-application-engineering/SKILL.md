---
name: react-application-engineering
description: Build or change application behavior in React and Next.js projects using JavaScript or TypeScript. Use for components, hooks, state, routing, data loading, forms, and client/server boundaries; use product-ui alongside it when visual design or accessibility is a main part of the task.
---

# React Application Engineering

## Purpose

Implement reliable React application behavior that fits the existing repository, framework version, data flow, and design system.

## Workflow

1. **Read the project before choosing a pattern.** Inspect its package manifest and lockfile, React and framework versions, scripts, route structure, state and data libraries, nearby tests, and existing component conventions. Follow the installed version and established patterns; do not introduce a second way to solve the same problem without a concrete need.
2. **Define the behavior.** Identify the user action, expected result, affected route or components, data boundaries, and relevant loading, empty, error, success, and disabled states. Keep the change scoped to the requested behavior.
3. **Choose clear ownership for data and state.** Keep temporary interaction state near its owner; put shareable state in the URL when the app already does so; use the project's established server-state and shared-store patterns. Derive values from props and state during render instead of storing duplicate state. Keep network, storage, and other untrusted inputs at explicit validation boundaries.
4. **Shape components around responsibilities.** Reuse existing components and hooks. Prefer a small number of composable components over a configurable abstraction with no demonstrated reuse. Keep rendering pure; handle user actions in event handlers. Use Effects to synchronize with external systems, and clean up subscriptions, timers, listeners, or requests when needed.
5. **Implement a complete slice.** Preserve existing API, route, and component contracts. Keep loading and failure behavior visible, prevent stale asynchronous results from replacing newer state, and keep server-only data or secrets out of client code in frameworks that split server and client execution.
6. **Check the result with project tools.** Run the relevant existing type-check, lint, tests, or build steps when the task calls for verification. Add or update behavior-focused tests using the project's current test setup. Do not install a framework or test runner just to validate the change. For visual or accessibility work, also apply [Product UI](../product-ui/SKILL.md).

## React checks

- Keep component and Hook call order stable, and avoid mutating props, state, or shared objects during render.
- Use stable item identity for list keys when items can move, be inserted, or be removed.
- Do not use an Effect to calculate derived display data or respond to a specific user event. Use an Effect when synchronizing with an external system, and handle cleanup and stale results.
- Do not add memoization by default. Use it only when the project's behavior or measurements justify it, and keep the calculation pure.
- Match server rendering and client rendering assumptions in frameworks that support both. Access browser-only APIs only in the appropriate client/runtime boundary.

## Completion evidence

- The requested user flow works within the project's existing conventions.
- Relevant interaction and data states are handled.
- Changed behavior has appropriate coverage when the repository provides a test setup.
- Report the checks run and any material verification that could not be performed; do not claim checks passed without evidence.

## References

- [React: Rules of React](https://react.dev/reference/rules)
- [React: You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [React: Rendering Lists](https://react.dev/learn/rendering-lists)
- [Next.js: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
