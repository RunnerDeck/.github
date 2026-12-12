# Development process

<p align="center"><img src="../profile/assets/neon-v1.7/final02/headers/process.svg" alt="Development process — Scope, validation and review" width="480" /></p>

[Organization Hub](../README.md) · [Organization handbook](../organization/README.md) · [Brand system](../profile/BRANDING.md)

A proposed lightweight workflow for the current development stage.

| Phase | Expected evidence |
| --- | --- |
| Intake | A concrete issue or decision with objective and acceptance criteria |
| Design | Scope, constraints, security considerations and alternatives |
| Implementation | Focused change with reviewable diff |
| Validation | Applicable tests, platform notes and known failures |
| Review | Maintainer review and required GitHub checks |
| Release readiness | Verified artifact, licensing, release notes and rollback plan |

Use the public Organization Hub for non-sensitive feedback; implementation tasks may require a separate authorized private workspace. Track stages honestly: planned, in progress, implemented, tested, verified. Do not infer completion from a roadmap entry.

For documentation-only changes, verify links and content without unnecessarily invoking self-hosted runners. For future desktop changes, validate Windows and Linux builds independently. CI configuration and release signing are separate workstreams and are not enabled by this document.
