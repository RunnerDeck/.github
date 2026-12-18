<h1 align="center"><img src="https://raw.githubusercontent.com/RunnerDeck/.github/f70f985cc0e1ef38f2c58df9145a96f966234004/profile/assets/neon-v1.8/banners/design.png" alt="RunnerDeck — Design System" width="100%" /></h1>

[Organization Hub](../README.md) · [Organization handbook](../organization/README.md) · [Brand system](../profile/BRANDING.md)

**Version 1.0.0-draft** — shared technical foundation for RunnerDeck branding v1.7. Visual acceptance and publication pending. This is not an application release.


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


## ORG-02 branch preview

The standalone template activates the optional `rd-neon` class: layered neon edges, gradient separators, dark dimensional surfaces and matching section artwork. Existing 22 tokens remain unchanged. GitHub Markdown uses separate static SVG graphics, not injected CSS. [Visual assets](../profile/assets/neon-v1.7/).

---

<p align="center"><sub>Independent project · Proprietary freeware · Design v1.8 · Limited acceptance · Visual review pending</sub></p>

<p align="center"><sub>Keep credentials, API keys, private logs and infrastructure details out of public issues. <a href="https://github.com/RunnerDeck/.github/blob/main/SECURITY.md">Security guidance</a></sub></p>
