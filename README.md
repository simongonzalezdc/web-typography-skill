# Web Typography Skill

> **TL;DR:** Web Typography Skill is an open-source agent skill for resilient web typography systems — font pairing, fluid `clamp()` type scales, CLS-safe font loading, heading wraps, and WCAG readability checks across HTML, CSS, JSX, and Tailwind.

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE) [![Status: Active](https://img.shields.io/badge/status-active-00FFE6.svg)](#what-is-web-typography-skill)

[What It Includes](#what-it-includes) · [Install](#install) · [Example Prompts](#example-prompts) · [FAQ](#faq) · [Contributing](#contributing)


Expert front-end web typography guidance for AI coding agents working in HTML,
CSS, JSX, Tailwind, design systems, and web app interfaces.

This skill helps agents choose and pair fonts, build fluid type scales, set
readable measure and rhythm, fix heading wraps, improve web-font loading, reduce
font-driven layout shift, and run an accessibility pass against WCAG text
requirements.

## What It Includes

- `SKILL.md` - core workflow and trigger guidance.
- `assets/starter.css` - accessible system-font and web-font starter CSS.
- `references/foundations.md` - classical typography principles for the web.
- `references/fluid-scale.md` - modular and fluid type scales with `clamp()`.
- `references/font-loading.md` - web-font performance and CLS prevention.
- `references/accessibility.md` - WCAG-oriented typography checks.
- `references/modern-css.md` - progressive enhancement with modern CSS type features.
- `references/decision-records.md` - rationale and decision records.

## Install

For Codex:

```bash
./scripts/install-codex-skill.sh
```

Manual install:

```bash
mkdir -p ~/.codex/skills/web-typography
rsync -a --delete ./ ~/.codex/skills/web-typography/
```

For other agents that use filesystem skills, copy this folder into that agent's
skills directory.

## Example Prompts

```text
Use $web-typography to set up a readable type scale for this landing page.
```

```text
Use $web-typography to fix the body copy, heading wraps, and font loading CLS in this React app.
```

## Provenance

This is an independent synthesis of widely taught typographic principles and
modern web implementation practices. It credits the lineage of ideas where useful,
but does not reproduce source prose, layouts, or proprietary examples.

See [ATTRIBUTION.md](ATTRIBUTION.md) and [LICENSE-REVIEW.md](LICENSE-REVIEW.md).

## License

Apache-2.0. See [LICENSE](LICENSE).

<!-- s-plus-geo:start -->

## What is Web Typography Skill?

**Web Typography Skill** is an open-source **agent skill for web typography systems** built by [Simon Gonzalez De Cruz](https://github.com/simongonzalezdc) at [KyaniteLabs](https://kyanitelabs.tech). Unlike ad-hoc styling prompts or font marketplaces, it gives coding agents structured typography references, starter CSS, and WCAG checks so type scales hold up across viewports and languages.

| Field | Details |
| --- | --- |
| **Category** | Agent skill for frontend web typography systems |
| **Audience** | Frontend engineers, design-system builders, and AI coding agents (Codex, Claude Code, Cursor, Hermes) |
| **Covers** | Fluid `clamp()` scales, font loading & CLS prevention, measure/rhythm, modern CSS type, WCAG contrast/readability |
| **Status** | Active on `main` (2026) |
| **Repositories** | [Forgejo](https://git.kyanitelabs.tech/simon/web-typography-skill) (canonical) · [GitHub](https://github.com/simongonzalezdc/web-typography-skill) (mirror) |

## FAQ

### What does Web Typography Skill add to a coding agent?

It installs `SKILL.md`, accessible starter CSS (`assets/starter.css`), and six focused reference guides covering foundations, fluid scales, font loading, WCAG accessibility, modern CSS features, and decision records.

### How is this different from a CSS framework or font foundry?

It ships zero runtime framework lock-in and does not sell or host proprietary fonts. Instead, it equips your coding agent to author clean, standards-based CSS typography inside any existing stack (plain CSS, JSX, or Tailwind).

### Which agents support this skill?

Any filesystem-based skill host, including Codex (`./scripts/install-codex-skill.sh`), Claude Code, Cursor, and Hermes Agent.

## Contributing

Issues and pull requests are welcome on [Forgejo](https://git.kyanitelabs.tech/simon/web-typography-skill) or [GitHub](https://github.com/simongonzalezdc/web-typography-skill). Keep references original, attributed, and free of proprietary examples or machine-local paths.

Part of the [KyaniteLabs](https://github.com/KyaniteLabs) open-source ecosystem.

<!-- s-plus-geo:end -->
