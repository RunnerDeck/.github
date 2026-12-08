<!-- RunnerDeck Organization Profile v1.2 -->
<p align="center">
  <img src="https://raw.githubusercontent.com/RunnerDeck/.github/main/profile/assets/runnerdeck-banner.png" alt="RunnerDeck — Self-hosted GitHub Actions runner management" width="100%" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/RunnerDeck/.github/main/profile/assets/badges/development.svg" alt="Development: In progress" />
  <img src="https://raw.githubusercontent.com/RunnerDeck/.github/main/profile/assets/badges/platforms.svg" alt="Target platforms: Windows and Linux" />
  <img src="https://raw.githubusercontent.com/RunnerDeck/.github/main/profile/assets/badges/runners.svg" alt="Focus: Self-hosted runners" />
</p>

<p align="center">
  <a href="https://www.githubstatus.com/"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fwww.githubstatus.com%2Fapi%2Fv2%2Fcomponents.json&amp;query=%24.components%5B%3F%28%40.id%3D%3D%22br0l2tvcx85d%22%29%5D.status&amp;label=GitHub+Actions&amp;color=09687e&amp;labelColor=21262d&amp;style=for-the-badge&amp;logo=githubactions&amp;logoColor=white&amp;cacheSeconds=300" alt="GitHub Actions service status" /></a>
</p>

<p align="center">
  <a href="https://github.com/orgs/RunnerDeck/repositories">Repositories</a> ·
  <a href="https://www.githubstatus.com/">GitHub Status</a> ·
  <a href="https://docs.github.com/en/actions">GitHub Actions Docs</a>
</p>

---

## About

RunnerDeck is an independent software project building a native desktop application for managing and monitoring self-hosted GitHub Actions runners. The goal is to make runner setup, day-to-day operations and troubleshooting more accessible to individual developers, teams and organizations.

> **Development status:** In development. The features and platforms below describe intended capabilities, not a claim of production readiness.

## Development focus

| Area | Intended capabilities | Stage |
| --- | --- | --- |
| Native desktop foundation | Responsive, accessible desktop experience | Current focus |
| Runner management | Runner configuration, lifecycle and health visibility | Core goal |
| GitHub Actions integration | Workflow and job visibility | Core goal |
| Windows and Linux | Native environments and WSL where applicable | Target platforms |
| Standard diagnostics | Connectivity, dependency and log analysis | Planned |
| AI-assisted diagnostics | Optional local and online AI-assisted troubleshooting | Planned |
| Security and credentials | Protected credential handling and permissions | Planned |
| Settings and notifications | Preferences, alerts and integrations | Planned |

## GitHub Actions service status

The badge above reads the official GitHub Actions component status through Shields.io. It updates automatically, subject to caching; click it for incident details. The badge reports **GitHub's service status**, not the availability of individual RunnerDeck runners or their jobs. Badge color is neutral and does not indicate service health; read the displayed status text.

## Technical direction

| Layer | Technology / target |
| --- | --- |
| Desktop application | C++ and wxWidgets |
| Build system | CMake |
| Windows toolchain | MSVC |
| Linux toolchain | GCC |
| CI/CD | GitHub Actions with self-hosted runners |

These technology targets remain subject to dependency verification, implementation and testing.

## Development roadmap

| Horizon | Focus |
| --- | --- |
| 1 — Foundation | Native dependencies, build environment, application foundation |
| 2 — Core desktop | Runner lifecycle, GitHub integration and workflow visibility |
| 3 — Diagnostics and usability | Standard diagnostics, credentials, settings and notifications |
| 4 — Validation and maturity | Cross-platform testing, documentation, release preparation; evaluate AI-assisted diagnostics and optional extensions |

The roadmap is directional, not a release schedule. No dates or completion claims are implied.

## Long-term vision — distant future

RunnerDeck may eventually explore advanced server management, remote system administration, centralized infrastructure management, distributed monitoring and enterprise capabilities.

**These are exploratory ideas for the distant future, not part of current development priorities.** There are no implementation commitments or release dates. The primary focus remains the desktop application for self-hosted GitHub Actions runner management.

## Repositories and participation

Explore the [RunnerDeck repositories](https://github.com/orgs/RunnerDeck/repositories) for available resources, documentation and repository-specific contribution guidelines.

Please do not share access tokens, API keys, private logs or sensitive infrastructure details in public issues. Follow repository-specific security and reporting instructions where available.

---

*Independent project. Not an official GitHub product.*
