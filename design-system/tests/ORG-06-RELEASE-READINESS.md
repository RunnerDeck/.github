# RunnerDeck v1.7 — ORG-06 joint acceptance

2026-12-09. Branding only, not a software release. Static validation passed; visual acceptance pending. Release not authorized.

## Review inputs

- Organization: RunnerDeck/.github @ `225d0e4844f31246ed7d35c2d6bd4b33d9a5360f`
- Product: RunnerDeck/RunnerDeck @ `9b6fdb59d27463e8567387eb642bc9dcf1b0f438cf29e0d44336f33a05b6f522`
- Branch: `branding/v1.7-neon-evolution` in both repositories.
- Main unchanged: organization `633593357e5f4d7126bcff1cc1015b05117de625`; product `6af40788fd7be8c9576f81c185358f682c7d9fe1c3d094d8833d156e08edfc79`.

## Evidence

| Check | Result |
| --- | --- |
| Complete candidate trees | 59 + 15 files; no original paths removed |
| Original assets, policy and license | Original eight artwork files, eight organization policy/template files, product LICENSE and three substantive product documents retain their blob IDs |
| Original WebP | Remote bytes: 94,210; SHA-256 `a3db0d547e9e2efc09d5c1bab813517913c6221d00a0ca4c91d39099fd855f34`; Git blob `bfdd9394bb2ea4040a609c74dcbd0d2c6a9d1415`; exact match |
| Static navigation | 12 pages, 132 relative references, 13 pinned shared image references, no missing paths, one HTML anchor confirmed |
| Image alternatives | 62 img elements have alt attributes; no explicitly authored image-only anchor with empty alt |
| New SVGs | 29 source-pattern checks passed: labeled, no detected script, event handler, foreignObject or external src/href |
| Solid text contrast | 13.68–20.30:1 for tested foreground/background pairs |
| New icon contrast | 4.65–12.82:1 against #07111C; historical violet #9243F5 is 3.93:1, decorative for normal text |
| Browser evidence | ORG-03 activation page and WebP element confirmed in connected tab; ORG-04/05 current browser views unavailable |
| Prior local render | ORG-03 desktop/mobile checks only; final candidate screenshots pending |

SHA-256 was recomputed from remote decoded bytes with the standard abc self-test. SVG source-pattern inspection is not full XML or runtime security validation. Solid contrast does not establish rendered WCAG compliance.

## Open acceptance gates

- [ ] Inspect current candidate pages, image loading and external link activation.
- [ ] Desktop/mobile and light/dark screenshots; verify spacing, clipping, overflow and readability.
- [ ] Keyboard traversal, visible focus, screen-reader link names and rendered contrast.
- [ ] Check small image-embedded text at narrow widths; retain real-text alternatives.
- [ ] Review final branding labels and coordinated cross-repository navigation.
- [ ] Freeze reviewed commits and obtain separate owner authorization for each merge.

## Release plan — proposed, not executed

Complete visual gates and fix defects only on development branches. Review final diff and freeze candidate SHAs. Coordinate v1.7 labels and shared links, retaining truthful product status. With separate authorization, publish organization first, product second. Verify public pages after publication and retain previous main SHAs for reviewed rollback. No force pushes, source code release, runner jobs, tags or merges authorized.

**Decision: not ready to merge. Public branding remains v1.6.**
