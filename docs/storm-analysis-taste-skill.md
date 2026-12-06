# STORM analysis: Taste Skill

**Reviewed:** 2026-12-06  
**Upstream reviewed:** [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill), repository README and `skills/taste-skill/SKILL.md` (upstream identifies the release as `tasteskill 2.5.1`).  
**Local comparison:** [`product-ui`](../skills/product-ui/SKILL.md) and the repository's [portable skill design](portable-skill-design.md).

## S — Scope and strengths

Taste is a focused frontend art-direction toolkit for company sites. Its current upstream workflow combines a business-type classification, screen-by-screen planning, design tokens and hero-layout selection, photo and icon handling, motion/effects guidance, copy checks, browser screenshots, responsive consistency checks, and a finish gate. It ships a large collection of `assets/`, `library/`, `references/`, and `scripts/`, not just a prompt. It also documents Node 22+ and Chrome/Edge/Chromium as prerequisites, with optional ffmpeg. The upstream states the tooling does not install dependencies or require API keys.

Strong patterns worth adopting:

- Translate the brief and the kind of business into a deliberate visual direction.
- Use coherent design tokens and composition instead of defaulting to generic repeated cards.
- Prefer real product UI and relevant imagery; label stand-ins and do not invent facts.
- Inspect the page in a real browser at desktop and mobile widths when the environment supports it.
- Include fallbacks for reduced motion, narrow screens, and unsupported visual effects.

## T — Trade-offs and limits

The upstream skill is intentionally opinionated for polished marketing websites. Its house rules include strict section-height and page-structure prescriptions, random/dealt design decisions, categorical style bans, and a detailed final gate. Those can work as a reproducible house style for the intended website-building use case, but they are poor universal defaults for product interfaces, internal tools, content sites, or applications governed by an existing design system.

Its scripts and assets are a major part of the offering. Installing only `SKILL.md` would not provide the documented browser checker, asset library, or finish gate. Vendoring the full package would add a substantial, fast-changing third-party surface area and introduce a Node/browser runtime burden for users who only need design guidance.

## O — Options and fit

| Option | Benefits | Costs and risks | Decision |
| --- | --- | --- | --- |
| Keep only `product-ui` | One general interface workflow; no duplication | Does not give art direction an explicit trigger or workflow | Insufficient for the user's request |
| Vendor upstream 2.5.1 intact | Preserves its asset library, deterministic tools, checker, and finish gate | Large maintenance burden; narrower assumptions; upstream scripts and requirements must be kept current | Do not adopt as the default repository skill |
| Adapt its design judgment as a focused skill | Adds distinct art-direction guidance while reusing `product-ui` for implementation; light and host-neutral | Does not include Taste's checker, assets, or gate | **Selected** |

## R — Risks and mitigations

- **Overlap with `product-ui`:** the new skill limits itself to visual direction and design judgment, and points implementation/accessibility work to `product-ui`.
- **Over-prescription:** it avoids upstream's global style bans, fixed section counts, and randomized choices; the project and user brief remain authoritative.
- **Unsupported verification claims:** it requires the agent to disclose when browser inspection is unavailable and forbids claiming checks that were not run.
- **Third-party maintenance:** the adaptation records the upstream source and version reviewed; it does not copy or silently mirror upstream code or assets.
- **License and distribution:** the upstream declares MIT. The selected adaptation summarizes workflow concepts and links to the source; it does not redistribute the upstream package. If the full package is later vendored, include the upstream license and provenance metadata.

## M — Measures and adoption

The skill is considered useful if a representative landing-page request produces a specific direction tied to the brief, improves visual variety without breaking the existing design system, remains responsive and accessible, and avoids unsupported claims. Review it against `product-ui` after use on several contrasting briefs (for example a SaaS page, a local business site, and an existing product redesign). If it merely repeats the general implementation workflow or pushes the same look across these cases, narrow or remove it.

The repository now includes `frontend-design-taste` as an opt-in-by-trigger first-party skill. The full upstream package was not installed in this checkout because direct GitHub cloning is blocked in this environment; the connector exposed the upstream skill text and metadata but not a local package archive. The repository's global installer links all non-optional first-party skills, so this new skill will be included by the normal install once that installer can write to the user's global skill directories.

## Sources

- [Taste Skill repository README](https://github.com/Leonxlnx/taste-skill) — upstream scope, installation options, package contents, prerequisites, and license.
- [Taste Skill `SKILL.md`](https://github.com/Leonxlnx/taste-skill/blob/main/skills/taste-skill/SKILL.md) — current workflow, rules, browser checks, runtime requirements, and hook.
- [`product-ui`](../skills/product-ui/SKILL.md) — local workflow this addition complements.
- [Portable skill design](portable-skill-design.md) — package, portability, and authoring constraints.
