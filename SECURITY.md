# Security Policy

This repository contains Markdown documentation only — no executable code, no dependencies, no build artifacts. Its threat surface is correspondingly small, but real:

**In scope:**
- A documented command that is destructive, leaks secrets (e.g. a scan that echoes secret values into logs), or is otherwise unsafe for a literal-following AI agent to execute
- Guidance that, followed as written, weakens a consumer's security posture (e.g. a guardrail presented as a boundary)
- Accidentally committed secrets or personal data

**Out of scope:**
- Vulnerabilities in Claude Code itself (report to Anthropic)
- Issues in the third-party projects cited as examples

## Reporting

Open a GitHub issue for anything that is not sensitive. For anything involving leaked credentials or an actively dangerous documented command, use GitHub's private vulnerability reporting on this repository instead of a public issue.

Reports of unsafe documented commands are treated as blocking defects — the library's own review history includes exactly one such finding (a secrets-echoing grep), fixed before release.
