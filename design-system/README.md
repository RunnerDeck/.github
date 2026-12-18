# RunnerDeck Design System

<p align="center"><img src="../profile/assets/neon-v1.7/org07/headers/design.svg" alt="Technical Design System — Shared tokens, components and validation" width="100%" /></p>

[Organization Hub](../README.md) · [Organization handbook](../organization/README.md) · [Brand system](../profile/BRANDING.md)

**Version 1.0.0-draft** — shared technical foundation for RunnerDeck branding v1.7 RC1 (preview); published branding remains v1.6. Visual acceptance pending. This is not an application release.

![RunnerDeck Organization Hub](../profile/assets/neon-v1.7/org03/organization-hub-original.webp)

| Resource | Purpose |
| --- | --- |
| [Brand guidelines](docs/BRAND-GUIDELINES.md) | Visual and accessibility rules |
| [Source provenance](docs/SOURCES.md) | Original asset identities and measurement limitations |
| [CSS tokens](tokens/colors.css) · [JSON tokens](tokens/colors.json) | Shared palette |
| [Typography](tokens/typography.json) · [Effects](tokens/effects.css) | Proposed implementation values |
| [Components](components/runnerdeck.css) | Reusable panel, grid, button and focus styles |
| [Preview HTML](templates/preview.html) | Download/clone this repository and open locally; GitHub displays source |
| [Validation](tests/VALIDATION.md) | Static checks and contrast calculations |
| [ORG-06 joint acceptance](tests/ORG-06-RELEASE-READINESS.md) | RC1 evidence and open release gates |
| [Continuation log](docs/CONTINUE.md) | Current state and next steps |
| [Changelog](CHANGELOG.md) | Version history |

Keep this directory and the existing profile assets together. Import `components/runnerdeck.css` to use the standalone preview styling; scope or adapt it when embedding in an application. No build, external fonts or network dependencies. Native desktop implementation (Rust and Slint) remains separate.

Independent project. Not an official GitHub product.

## ORG-02 branch preview

The standalone template activates the optional `rd-neon` class: layered neon edges, gradient separators, dark dimensional surfaces and matching section artwork. Existing 22 tokens remain unchanged. GitHub Markdown uses separate static SVG graphics, not injected CSS. [Visual assets](../profile/assets/neon-v1.7/).
