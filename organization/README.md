<h1 align="center"><img src="https://raw.githubusercontent.com/RunnerNerve/.github/848477c747b8edca189d08ffc99eb1a38374293d9be31e2658e2d05eff0f9810/profile/assets/neon-v1.9-runnernerve/banners/handbook.png" alt="RunnerNerve — Organization Handbook" width="100%" /></h1>

**Public organization handbook** · [Publication history](SETUP-LOG.md)

This handbook organizes public documentation for an independent proprietary freeware project in development. It does not announce a software release or grant rights beyond the [existing license](https://github.com/RunnerNerve/RunnerNerve/blob/main/LICENSE).

<a name="organization-resources"></a>
<h2 align="center"><img src="https://raw.githubusercontent.com/RunnerNerve/.github/848477c747b8edca189d08ffc99eb1a38374293d9be31e2658e2d05eff0f9810/profile/assets/neon-v1.9-runnernerve/headers/resources.svg" alt="Project resources" width="100%" /></h2>

<p align="center"><a href="../README.md"><img src="https://raw.githubusercontent.com/RunnerNerve/.github/848477c747b8edca189d08ffc99eb1a38374293d9be31e2658e2d05eff0f9810/profile/assets/neon-v1.9-runnernerve/cards/hub.svg" alt="Organization Hub — Governance and community" width="44%" /></a> <a href="../design-system/"><img src="https://raw.githubusercontent.com/RunnerNerve/.github/848477c747b8edca189d08ffc99eb1a38374293d9be31e2658e2d05eff0f9810/profile/assets/neon-v1.9-runnernerve/cards/design.svg" alt="Design System — Neon tokens and components" width="44%" /></a></p>

<p align="center"><a href="DEVELOPMENT-PROCESS.md"><img src="https://raw.githubusercontent.com/RunnerNerve/.github/848477c747b8edca189d08ffc99eb1a38374293d9be31e2658e2d05eff0f9810/profile/assets/neon-v1.9-runnernerve/cards/process.svg" alt="Development Process — From issue to review" width="44%" /></a> <a href="https://github.com/RunnerNerve/.github/issues/new/choose"><img src="https://raw.githubusercontent.com/RunnerNerve/.github/848477c747b8edca189d08ffc99eb1a38374293d9be31e2658e2d05eff0f9810/profile/assets/neon-v1.9-runnernerve/cards/feedback.svg" alt="Feedback — Non-sensitive suggestions" width="44%" /></a></p>

| Repository | Responsibility |
| --- | --- |
| [RunnerDeck](https://github.com/RunnerNerve/RunnerNerve) | Public product presentation, licensing, roadmap and documentation |
| [.github](https://github.com/RunnerNerve/.github) | Organization profile, shared brand assets, design system, standards and public feedback |

| Resource | Purpose |
| --- | --- |
| [Governance](GOVERNANCE.md) | Decision-making and repository responsibilities |
| [Repository standards](REPOSITORY-STANDARDS.md) | Documentation, version control and quality gates |
| [Development process](DEVELOPMENT-PROCESS.md) | Proposed issue-to-release lifecycle |
| [Security policy](../SECURITY.md) | Safe handling and reporting of sensitive information |
| [Contributing](../CONTRIBUTING.md) | Public feedback and collaboration boundaries |
| [Community guidelines](../CODE_OF_CONDUCT.md) | Constructive and respectful participation |
| [Support](../SUPPORT.md) | Feedback and official GitHub resources |
| [Setup and handover](SETUP-LOG.md) | Implemented versus pending organization configuration |
| [Design system](../design-system/) | Central visual design tokens and components |

Use the [Organization Hub issue tracker](https://github.com/RunnerNerve/.github/issues/new/choose) for non-sensitive feedback. Product source code and release infrastructure are not established by this handbook.

## Product direction and technical reference

For current product information, see the [product documentation](https://github.com/RunnerNerve/RunnerNerve/tree/main/docs), [development roadmap](https://github.com/RunnerNerve/RunnerNerve/blob/main/docs/ROADMAP.md) and [technical direction](https://github.com/RunnerNerve/RunnerNerve/blob/main/docs/ARCHITECTURE.md).

RunnerDeck is in development for individual developers, home labs and teams. Its intended desktop experience brings runner administration, workflow visibility, monitoring and diagnostics together. The artwork illustrates the product direction, not released features.

| Development area | Intended experience |
| --- | --- |
| Runner management | Configure, organize and monitor runner lifecycles |
| GitHub Actions | Inspect workflows, jobs and execution logs |
| Diagnostics | Investigate connectivity, dependencies and host health |
| Security & credentials | Protect access and keep optional integrations user-controlled |
| Settings & notifications | Configure preferences and actionable alerts |

The Rust desktop foundation for Windows and Linux is the current focus. AI-assisted diagnostics are planned; broader Server and Hybrid concepts remain experimental and paused.

### Development focus

| Area | Intended capabilities and Stage |
| --- | --- |
| Native desktop foundation | **Intended capabilities:** Responsive, accessible desktop experience · **Stage:** Current focus |
| Runner management | **Intended capabilities:** Runner configuration, lifecycle and health visibility · **Stage:** Core goal |
| GitHub Actions integration | **Intended capabilities:** Workflow and job visibility · **Stage:** Core goal |
| Windows and Linux | **Intended capabilities:** Native environments and WSL where applicable · **Stage:** Target platforms |
| Standard diagnostics | **Intended capabilities:** Connectivity, dependency and log analysis · **Stage:** Planned |
| AI-assisted diagnostics | **Intended capabilities:** Optional local and online AI-assisted troubleshooting · **Stage:** Planned |
| Security and credentials | **Intended capabilities:** Protected credential handling and permissions · **Stage:** Planned |
| Settings and notifications | **Intended capabilities:** Preferences, alerts and integrations · **Stage:** Planned |

### GitHub Actions service status

Visit the [official GitHub Status page](https://www.githubstatus.com/) for current GitHub Actions availability and incident details. This reports **GitHub's service status**, not the availability of individual RunnerDeck runners or their jobs. No live runner or service status is embedded in this profile.

### Technical direction

| Layer | Technology / target |
| --- | --- |
| Desktop application | Rust; Slint is being evaluated for the user interface |
| Build system | Cargo |
| Windows toolchain | Rust Windows x64 target with the MSVC linker |
| Linux toolchain | Rust Linux x64; system dependencies and desktop compatibility verified separately |
| CI/CD | GitHub Actions with self-hosted runners |

These technology targets remain subject to dependency verification, implementation and testing.

### Development roadmap

| Horizon | Focus |
| --- | --- |
| 1 — Foundation | Native dependencies, build environment, application foundation |
| 2 — Core desktop | Runner lifecycle, GitHub integration and workflow visibility |
| 3 — Diagnostics and usability | Standard diagnostics, credentials, settings and notifications |
| 4 — Validation and maturity | Cross-platform testing, documentation, release preparation; evaluate AI-assisted diagnostics and optional extensions |

The roadmap is directional, not a release schedule. No dates or completion claims are implied.


[GitHub Actions documentation](https://docs.github.com/en/actions) · [Organization profile](../profile/README.md) · [Brand assets](../profile/assets/) · [Feedback templates](../.github/ISSUE_TEMPLATE/)

---

<p align="center"><sub>Independent project · Proprietary freeware · Neon v1.9 RunnerNerve · Limited visual acceptance</sub></p>

<p align="center"><sub>Keep credentials, API keys, private logs and infrastructure details out of public issues. <a href="https://github.com/RunnerNerve/.github/blob/main/SECURITY.md">Security guidance</a></sub></p>
