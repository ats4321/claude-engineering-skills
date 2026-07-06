# Contributing

This library is maintained like a codebase: additive by default, one owner per concept, every claim verifiable. The authoritative extension protocol is [`skills/LIBRARY.md` §5](skills/LIBRARY.md) — this file summarizes it and adds the GitHub workflow.

## Before writing anything

1. **Check the concept-ownership map** ([`skills/LIBRARY.md` §4](skills/LIBRARY.md)). Every major engineering concept has exactly one canonical owning skill. If your concept has an owner, extend that skill or add a cross-reference — never re-teach it elsewhere.
2. **Prefer extending over creating.** New skills are for genuinely distinct engineering disciplines only. Additions to an existing skill (examples, decision-tree branches, troubleshooting rows, validation criteria) are the default contribution shape.
3. **Never rename, reorganize, or change trigger descriptions** of existing skills without a maintainer-approved major-version change. Names and frontmatter descriptions are the library's public API — consumers' learned routing depends on them.

## Ground rules for content

- **General but specific.** Methodology must be a universal, self-justifying engineering rule with concrete commands and thresholds. It must remain fully valuable if copied into an unrelated repository.
- **Repository material is quarantined.** Anything specific to a particular repo (paths, commit hashes, constants, identifiers) goes ONLY in **Repository Examples** and **Provenance & Maintenance** sections, date-stamped, with re-verification commands. Worked Examples are generic or industry-canonical — never lifted from a specific repo.
- **Never invent** commands, flags, paths, or APIs. Verify before writing.
- **Label all uncertainty** explicitly: `Unknown`, `Candidate`, `Hypothesis`, or `Requires Verification`. Never present an assumption as a fact.
- **No secrets, usernames, or machine-specific absolute paths** anywhere.

## Skill format

New skills follow the house structure (see any second-wave skill, e.g. `skills/system-design/SKILL.md`, as the template):

Frontmatter (`name` ≤64 chars; `description` ≤1024 chars stating WHAT it does and WHEN to auto-load, trigger keywords front-loaded and non-colliding with siblings) → Purpose → Metadata (Prerequisites / Related Skills / Owns) → When to Use / When NOT to Use → Definitions & Mental Model → Core Methodology (numbered runbook, ≥1 decision tree, ≥1 checklist) → Discovery & Audit Commands → Failure Modes & Anti-patterns (table) → Worked Example → Repository Examples → Validation Criteria → Provenance & Maintenance.

Skills teach **judgment** — the why and the tradeoffs — not command lists.

## Review process

Every PR is reviewed against three lenses (the same lenses the library was built under):

1. **Factual accuracy** — commands and flags real; repo claims sourced and dated; frontmatter within limits; cross-references resolve.
2. **Engineering doctrine** — no contradiction with existing skills; no ownership violation; decision trees genuinely decisive; validation criteria mechanically checkable; nothing a literal-following agent could execute destructively.
3. **Reusability** — zero repo-material leakage outside the permitted sections; no unlabeled fragile guidance; degrades gracefully when cited repos are absent.

PRs that change `skills/LIBRARY.md` §4 (ownership) require explicit maintainer sign-off.

## Maintenance contributions

Drift fixes are the most welcome PRs: run any skill's **re-verification commands** (bottom of each file), and if reality has moved, update the example and re-stamp the date. A PR that only re-stamps verified examples is a good PR.

## Workflow

1. Fork, branch (`skill/<name>` or `fix/<area>`), make the change.
2. Update `skills/LIBRARY.md` in the same PR if you added a skill (inventory §1, decision tree §2 if routable, ownership §4) — the ownership map must never lag the skills.
3. Add a CHANGELOG entry under Unreleased.
4. Open the PR using the template; fill in the ownership-check section honestly.
