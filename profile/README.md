<!-- RunnerDeck Organization Profile v1.3 — Neon Cyber-Tech -->
<p align="center">
  <img src="https://raw.githubusercontent.com/RunnerDeck/.github/main/profile/assets/runnerdeck-banner.png" alt="RunnerDeck — Self-Hosted GitHub Actions Runners" width="100%" />
  <img src="https://raw.githubusercontent.com/RunnerDeck/.github/main/profile/assets/neon-profile.svg" alt="RunnerDeck is in development for Windows and Linux. Six planned modules: Runner Management, Diagnostics and Monitoring, AI Diagnostics, Security and Credentials, Settings and Configuration, Notifications. Long-Term Vision: future server and infrastructure management." width="100%" />
</p>

<p align="center">
  <a href="https://www.githubstatus.com/"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fwww.githubstatus.com%2Fapi%2Fv2%2Fcomponents.json&amp;query=%24.components%5B%3F%28%40.id%3D%3D%22br0l2tvcx85d%22%29%5D.status&amp;label=GitHub+Actions&amp;color=09687e&amp;labelColor=21262d&amp;style=for-the-badge&amp;logo=githubactions&amp;logoColor=white&amp;cacheSeconds=300" alt="GitHub Actions service status" /></a>
</p>

<p align="center">
  <a href="https://github.com/orgs/RunnerDeck/repositories">Repositories</a> ·
  <a href="https://www.githubstatus.com/">GitHub Status</a> ·
  <a href="https://docs.github.com/en/actions">GitHub Actions Docs</a>
</p>

<details>
<summary>Development roadmap &amp; technical information</summary>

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

</details>

<p align="center"><sub>Independent project. Not an official GitHub product.</sub></p>

Please do not share access tokens, API keys, private logs or sensitive infrastructure details in public issues.
