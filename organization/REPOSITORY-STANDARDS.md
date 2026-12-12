# Repository standards

<p align="center"><img src="../profile/assets/neon-v1.7/final02/headers/standards.svg" alt="Repository standards — Documentation and quality practices" width="480" /></p>

[Organization Hub](../README.md) · [Organization handbook](../organization/README.md) · [Brand system](../profile/BRANDING.md)

## Naming and scope

Use RunnerDeck casing in product-facing text. Prefer short descriptive names for future repositories, but create a new repository only when a distinct lifecycle, access boundary or distribution purpose justifies it. Do not create empty repositories merely to make the organization look larger.

## Documentation

Every active public repository should have a clear README with purpose, development status, links to central standards, license scope and support route. Use the existing [brand system](../profile/BRANDING.md) and [technical design system](../design-system/). Preserve original artwork; GitHub controls its own UI theme.

## Change management

Use focused commits and pull requests where branch rules require them. Prefer `docs:`, `feat:`, `fix:`, `test:` and `chore:` prefixes. Never bypass required reviews or checks. Record test evidence and known limitations; distinguish planned, implemented, tested and verified.

## Security and releases

Never commit credentials, private logs or unauthorized source. Use approved distribution channels. Verify artifact integrity with SHA-256 or stronger when actual releases exist; Git object IDs are not release security checksums. Do not create placeholder binaries, releases, workflows or claims of passing CI.

## Definition of done

Scope satisfied; relevant files and links checked; appropriate tests run or explicitly deferred; existing assets and license preserved; no unintended public disclosure; changes traceable to a commit or pull request.
