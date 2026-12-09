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

## ORG-06 — RC1 acceptance addendum (2026-12-09)

This addendum supersedes earlier pending browser-structure notes, not the historical test record. Branding v1.7 RC1 (preview); public branding remains v1.6. Not an application release.

| Repository | Reviewed input | RC1 candidate |
| --- | --- | --- |
| RunnerDeck/.github | `8a3f35cabd7dcd3e1ec2cbf5e041c068352902a2` | Commit containing this addendum |
| RunnerDeck/RunnerDeck | `9b6fdb59d27463e8567387eb642bc9dcf1b0f438cf29e0d44336f33a05b6f522` | `e2a949f66b168caf8e09137bad137fc98e254a9fb146035ec742bba091906aba` |

Both candidates use `branding/v1.7-neon-evolution`. Earlier structural browser checks confirmed Organization Hub (18/18 image elements), Organization Profile (14/14) and product README (18/18). The exact organization Accessibility Fix input corrected only seven alt attributes in README.md, profile/README.md and organization/README.md, with all 30 organization artwork blobs unchanged. The product README had 18/18 nonempty image alternatives. The following seven exact browser-markup retests passed at organization input `8a3f35cabd7dcd3e1ec2cbf5e041c068352902a2`, with five earlier PASS results retained and two final profile checks completed:

| Page | Image | Observed alt text | Result |
| --- | --- | --- | --- |
| Hub | organization-resources.svg | Organization resources | PASS |
| Hub | repository-directory.svg | Repository directory | PASS |
| Hub | repository-structure.svg | Repository structure | PASS |
| Hub | project-status.svg | Development status | PASS |
| Profile | runner-lifecycle.svg | Runner lifecycle | PASS |
| Profile | explore.svg | Explore RunnerDeck | PASS |
| Handbook | organization-resources.svg | Organization resources | PASS |

These are seven browser-markup PASS results at the reviewed input, not a fresh RC1 rendering test, screen-reader test or WCAG certification. RC1 scope is labels, navigation and acceptance documentation; the existing image elements and alt text are retained unchanged. All prior artwork SHA-256/blob, static navigation, license/policy and SVG evidence remains historical evidence for unchanged content. New navigation target paths are checked statically; live activation remains open.

### Open RC1 visual test matrix

| Test | Scope | Result |
| --- | --- | --- |
| Desktop light | 1280 / 1920 px | OPEN |
| Desktop dark | 1280 / 1920 px | OPEN |
| Tablet light | 768 px | OPEN |
| Tablet dark | 768 px | OPEN |
| Mobile light | 320 / 390 px | OPEN |
| Mobile dark | 320 / 390 px | OPEN |
| Actual image loading | Hub, profile, handbook, product and documentation index | OPEN |
| Keyboard and visible focus | Relevant links | OPEN |
| Screen reader | Accessible link names | OPEN |
| External navigation | Actual destination and anchor activation | OPEN |

Check clipping, overflow, readable image-embedded text and actual rendered contrast at the specified widths. Keep screenshots and evidence tied to the exact candidate SHAs. Validate relative profile paths on the real organization landing page after separately authorized publication; the repository file preview is not equivalent. No visual result is inferred from source inspection.

### Candidate navigation and release gates

RC1-specific product and organization links target the companion branding branch; canonical public identity, security, support, feedback and license remain public. The 13 existing product artwork references remain pinned to `225d0e4844f31246ed7d35c2d6bd4b33d9a5360f`. Do not remove preview labels or normalize RC1-specific links to public destinations until the separately authorized release preparation step. Revalidate exact final trees, freeze both SHAs and obtain owner authorization per repository. Organization first; verify before product publication. Public verification includes actual organization landing page behavior. Technical Design System 1.0.0-draft, product development status, paused Server/Hybrid concepts and proprietary freeware license are independent of branding.

### Rollback plan (proposed only)

Capture actual main SHAs immediately before any authorized publication. Historical verified public restore references: organization `633593357e5f4d7126bcff1cc1015b05117de625`, product `6af40788fd7be8c9576f81c185358f682c7d9fe1c3d094d8833d156e08edfc79`. If a release gate fails, stop publication, capture the failing commit and evidence, prepare reviewed revert commits for the affected branding changes while preserving subsequent legitimate edits, validate restoration and obtain separate rollback authorization. If both were published, revert product first, then organization; if only organization was published, revert only organization. Verify public pages and protected files. No forced update or destructive reset.

**RC1 is not ready to merge. Visual acceptance and separate publication authorization remain OPEN.**

## ORG-07 — Visual polish addendum (2026-12-09)

Owner screenshots of the RC1 Hub and product documentation index establish the desired neon visual direction and a visible uneven-card defect. Source inspection established mixed 480 × 200 (ORG-04) and 480 × 220 (ORG-05) card geometry at the same 48% display width. The ORG-07 organization candidate introduces separate 480 × 220 card variants under `profile/assets/neon-v1.7/org07/cards/` and 1000 × 112 resource headers under `profile/assets/neon-v1.7/org07/headers/`. Existing artwork and content remain preserved. The seven Accessibility Retest PASS rows above remain historical evidence at their exact input; their labels are preserved in the presentation pages. New header alternatives are descriptive, not screen-reader-tested.

Inputs: organization `0ba1fb1cf407249908a95e4945be7adf21660843`; product `e2a949f66b168caf8e09137bad137fc98e254a9fb146035ec742bba091906aba`. Organization candidate: commit containing this addendum. Companion product candidate must be verified separately. Prior 13 pinned shared references describe the previous candidate; shared card references are to use the exact new organization commit, while existing hero and badge pins remain fixed. No prior result is erased or silently upgraded. All ten RC1 final visual criteria remain OPEN for the new candidates. In particular, verify actual equal card edges and spacing, narrow-width labels, light/dark appearance, image loading, keyboard, screen reader and external navigation. No merge, tag or publication authorized.

## ORG-07 R2 — Professional layout refinement (2026-12-09)

Inputs: organization `5260c6fc1c13cee28d456b7068b360b8145c1499`, product `145d5706de8b0361f6e313c5a87ebe614828ebb07008d31eeeaa6d426b4ee6fa`. The available browser tabs were inspected before implementation and remained pinned to the older RC1 inputs; the owner screenshots also showed the previous presentation. R2 decisions therefore use the exact ORG-07 source and the visible layout issues, not a claim of a fresh rendered ORG-07 pixel test. The uniform 480 × 220 card assets remain unchanged. The Hub and profile strips are moved ahead of their cards, the handbook introduction precedes its resource strip, and the profile reuses the existing wide banner with the full original portrait and alt text retained in a details section. Keep semantic heading text, native tables, real-text navigation and every earlier status/security qualifier. The seven previously proven alternative labels remain in the source; no new screen-reader or pixel result is claimed. All ten visual test gates remain OPEN for R2, including actual profile details expansion and mobile reading order. No publication or merge authorized.
