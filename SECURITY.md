# RunnerDeck security guidance

<p align="center"><img src="profile/assets/neon-v1.7/org07/headers/security.svg" alt="Security — Responsible disclosure and safe handling" width="100%" /></p>

[Organization Hub](README.md) · [Organization handbook](organization/README.md) · [Brand system](profile/BRANDING.md)

RunnerDeck is in development. No supported production release is asserted by this policy.

## Reporting security concerns

Do not report vulnerabilities, exploit details, credentials or private logs through public issues or pull requests. If the repository Security tab offers an enabled private vulnerability reporting form, use it. A dedicated private reporting channel has not been verified; if no private route is available, wait for an authorized confidential contact to be established rather than publishing details. No response-time or bounty commitment is made.

## Safe handling

Revoke or rotate exposed credentials using the relevant provider; do not assume deleting a public file removes it from history. Redact logs, hostnames, tokens and identifying data before sharing. Future runner controls should use least privilege, explicit authorization and auditable actions.

For GitHub platform incidents, consult [GitHub Status](https://www.githubstatus.com/) and [GitHub security documentation](https://docs.github.com/en/code-security). Those resources do not report the status of individual RunnerDeck runners.

See [repository standards](organization/REPOSITORY-STANDARDS.md) for change and release safeguards.
