<h1 align="center"><img src="https://raw.githubusercontent.com/RunnerNerve/.github/6b28cea29a63dc4e98f08647b6027428acc0ed0d2e374e6f7b2ff19b6a269ebf/profile/assets/neon-v1.8/banners/design.png" alt="RunnerNerve — Design System" width="100%" /></h1>

[Organization Hub](../README.md) · [Organization handbook](../organization/README.md) · [Brand system](../profile/BRANDING.md)

**Technical specification 1.0.0-draft** · [Neon v1.8 assets](https://github.com/RunnerNerve/.github/blob/172373f577eefe28b11544a05f4cb08ee57febf7847cd2b98a7e92536dd1527b/profile/assets/neon-v1.8/manifest.json) · [Name-only asset manifest](https://github.com/RunnerNerve/.github/blob/6b28cea29a63dc4e98f08647b6027428acc0ed0d2e374e6f7b2ff19b6a269ebf/profile/assets/neon-v1.8/name-only-manifest.json)

The public GitHub pages use static banners, badges and cards. The standalone component preview demonstrates earlier design work. Formal accessibility and cross-platform visual acceptance remain open.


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

Keep this directory and the existing profile assets together. Import `components/runnerdeck.css` to use the standalone preview styling; scope or adapt it when embedding in an application. No build, external fonts or network dependencies. The Rust desktop implementation remains separate; these assets are visual references, not shipped product code.


## Historical ORG-02 preview

The standalone template activates the optional `rd-neon` class: layered neon edges, gradient separators, dark dimensional surfaces and matching section artwork. Existing 22 tokens remain unchanged. GitHub Markdown uses separate static SVG graphics, not injected CSS. [Visual assets](../profile/assets/neon-v1.7/).

---

<p align="center"><sub>Independent project · Proprietary freeware · Neon v1.8 · Limited visual acceptance</sub></p>

<p align="center"><sub>Keep credentials, API keys, private logs and infrastructure details out of public issues. <a href="https://github.com/RunnerNerve/.github/blob/main/SECURITY.md">Security guidance</a></sub></p>
