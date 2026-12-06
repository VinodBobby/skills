---
name: frontend-design-taste
description: >-
  Shape a distinctive visual direction for a company site, landing page, or polished web interface
  when the brief asks for stronger art direction, less generic AI-looking output, or a more coherent
  visual identity. Use alongside product-ui for the implementation workflow; this skill focuses on
  visual concept, hierarchy, and design decisions.
---

# Frontend Design Taste

Give the interface a clear visual point of view that fits the product, audience, and existing brand.
Use the project's design system when one exists. Make deliberate choices and explain them through
the result, rather than adding decoration to make a page feel distinctive.

## Workflow

1. **Read the context.** Inspect the brief, existing pages, component library, design tokens, content,
   and available brand assets. Identify the audience, the main user task, the product's character,
   and any visual requirements. Preserve established conventions unless the user asks for a redesign.
2. **Choose a visual direction.** Write a short direction statement that names the intended mood and
   the reason it fits. Select a small set of references or brand cues when provided. Do not copy a
   reference page's layout, wording, code, images, or signature effect.
3. **Set the system before details.** Establish hierarchy, type roles, color roles, spacing rhythm,
   content width, image treatment, and component behavior. Use existing tokens where possible; add
   only the tokens needed to express this direction. Keep repeated patterns consistent.
4. **Design around the content.** Give the primary action and key information clear priority. Use
   real product UI, meaningful illustrations, or relevant photography when available. Do not invent
   customer stories, product capabilities, metrics, or other factual claims. Mark any requested
   placeholder as a placeholder.
5. **Add motion with a purpose.** Use restrained transitions to clarify state or add feedback.
   Respect reduced-motion preferences and keep all content available without animation. Avoid motion
   that competes with reading or makes controls harder to use.
6. **Check the result.** Use the project's preview or browser tools when available. Review the main
   viewport and a narrow viewport for hierarchy, overflow, spacing, image crops, and contrast. If a
   live preview is unavailable, inspect the code against these same criteria and state that visual
   inspection was not available.
7. **Finish with a concise handoff.** Summarize the visual direction and the main choices. Mention
   any missing assets, unverified states, or assumptions that affect the result.

## Quality bar

- The first screen communicates what the product is and gives the main action a clear place.
- Typography, color, spacing, and composition support the same visual direction.
- Each section has a clear job; repeated sections do not all use the same visual arrangement by
  default.
- Images and illustrations are relevant, correctly credited when required, and not presented as
  client-owned assets unless they are.
- Components have complete interactive states and remain accessible by keyboard and assistive
  technology. Follow `product-ui` for implementation details and its accessibility checklist.
- Responsive layouts preserve hierarchy and usability rather than merely shrinking the desktop
  composition.
- Visual effects are justified by the product and remain performant, accessible, and optional when
  the platform cannot render them.

## Boundaries

- Do not impose a new visual identity on an existing product without a request to redesign it.
- Do not apply a fixed art style, palette, font, section count, or motion recipe to every project.
- Do not use visual polish to hide missing functionality, weak content, or an unclear user task.
- Do not claim browser checks, accessibility checks, or performance checks that were not run.

## Related skills

- Use `product-ui` for interface planning, implementation, accessibility, interaction states, and
  project-native conventions.
- Use `figma-design` when the work needs to be created or revised in Figma.

## Upstream inspiration

This skill adapts the art-direction and visual-review ideas from [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill),
currently described upstream as `tasteskill 2.5.1`. This repository does not vendor its runtime,
assets, scripts, or finish-gate hook. The repository's STORM analysis records the adoption decision
and limitations in `docs/storm-analysis-taste-skill.md`.
