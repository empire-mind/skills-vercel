# Security policy

## Reporting a vulnerability

Do **not** open a public issue for a security problem in this repository.

Report privately to the repository owner (Eli Halvorson, EmpireMind) through
GitHub's private vulnerability reporting where enabled, or via the estate's
internal channels (Slack #empiremind). Include: the affected file or component,
a minimal reproduction, and the impact as you understand it.

## Scope notes

This estate handles credentials through 1Password and machine-secret stores
only — never commit secrets, tokens or keys to this repository. If you find a
credential in history, treat it as compromised and report it through the same
private route so it can be rotated.
