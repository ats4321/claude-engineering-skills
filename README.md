# Claude Engineering Skills

A 26-skill engineering methodology library for [Claude Code](https://docs.claude.com/en/docs/claude-code) — teaching investigation, debugging, design, validation, and AI engineering as operational runbooks that work in **any** repository.

![Skills](https://img.shields.io/badge/skills-26-blue) ![License](https://img.shields.io/badge/license-MIT-green) ![Format](https://img.shields.io/badge/format-Claude%20Skills-orange)

## What this is

Claude Code loads *skills* — Markdown documents with trigger descriptions — to specialize its behavior for a task. Most skill collections document a tool or a codebase. This library documents **how to engineer**: how to onboard into an unknown repository, debug systematically, design APIs, review code, make LLM systems reliable, and two dozen other disciplines, each written as an imperative runbook with decision trees, checklists, failure-mode tables, and validation criteria.

Every skill is repository-agnostic by construction. Repository-specific knowledge appears only inside clearly-marked **Repository Examples** and **Provenance & Maintenance** sections — dated, sourced, and carrying the exact commands to re-verify them. The methodology itself transfers verbatim into any codebase, company, or stack.

## Why it exists

Smaller and mid-tier models (and junior engineers) fail predictably: they patch symptoms instead of root causes, optimize before measuring, trust LLM output without contracts, and re-derive process from scratch every session. This library encodes the judgment of a principal engineer as loadable, checkable procedure — so the same discipline applies on the thousandth task as on the first.

## Who it is for

- **AI agents** (Sonnet-class and below) doing autonomous engineering work — the primary audience; every skill is written to be executed literally
- **Junior and mid-level engineers** who want operational runbooks rather than platitudes
- **Zero-context contributors** onboarding into unfamiliar codebases
- **Teams** who want a shared, versioned engineering doctrine that lives next to the code

## Key features

- **26 skills across 6 categories** — Repository & Discovery, Development, Architecture & Design, Quality, Research & Reasoning, AI Engineering
- **One canonical owner per concept** — retries, pinning, profiling, evaluation methodology, prompt versioning, and ~90 other concepts each have exactly one authoritative home ([`skills/LIBRARY.md` §4](skills/LIBRARY.md))
- **A routing decision tree** mapping any task to the right skills ([`skills/LIBRARY.md` §2](skills/LIBRARY.md))
- **Epistemic honesty built in** — every uncertain claim is labeled (Hypothesis / Candidate / Requires Verification); every volatile fact is date-stamped with a re-verification command
- **Self-maintaining** — each skill ends with a Provenance & Maintenance section; the library documents its own extension protocol

## Philosophy

The library encodes an explicit doctrine, applied uniformly:

- First principles; correctness over cleverness; evidence over intuition
- **Measurement before optimization** — no performance work without a baseline
- **Minimal sufficient complexity** — a seven-rung existence ladder gates every addition
- **Smallest correct change** at the root cause, never per-caller symptom patches
- **Proportionality** — security, tests, docs, and process sized to written need, not maximalism
- Deletion over addition; explicit tradeoffs; label all uncertainty

## Library architecture

```
skills/
├── LIBRARY.md                      # Entry point: inventory, decision tree,
│                                   # prerequisite graph, concept-ownership map,
│                                   # maintenance guide
└── <skill-name>/
    └── SKILL.md                    # One skill: frontmatter + runbook
```

Each `SKILL.md` follows a fixed structure: **Purpose → When to Use / When NOT to Use → Core Methodology** (numbered runbook, decision trees, checklists) **→ Discovery Commands → Failure Modes & Anti-patterns → Repository Examples → Validation Criteria → Provenance & Maintenance**. Skills added in the second wave additionally carry a **Metadata** block (Prerequisites / Related Skills / Owns); for the original wave, ownership is recorded in LIBRARY.md §4, which is the master record either way.

### Skill organization

| Category | Skills |
|---|---|
| Repository & Discovery | codebase-onboarding · failure-archaeology · architecture-analysis · research-methodology |
| Development | change-control · debugging-playbook · validation-and-testing · documentation-practices · configuration-management · dependency-management · build-and-release |
| Architecture & Design | system-design · api-and-interface-design · refactoring-playbook · engineering-minimalism |
| Quality | code-review-playbook · performance-engineering · observability-and-diagnostics · security-review-playbook |
| Research & Reasoning | proof-and-analysis · campaign-planning |
| AI Engineering | llm-system-design · llm-integration-reliability · agent-engineering · evaluation-frameworks · prompt-and-context-engineering |

One-sentence descriptions of every skill, the task→skill decision tree, and the prerequisite graph live in [`skills/LIBRARY.md`](skills/LIBRARY.md).

## Getting started

### Installation

Skills load from either your personal skills directory (all projects) or a project's skills directory (that project only):

```bash
# Personal — available in every Claude Code session
cp -R skills/* ~/.claude/skills/

# Per-project — versioned with the project, shared with your team
cp -R skills/* <your-repo>/.claude/skills/
```

Both forms copy the 26 skill directories plus `LIBRARY.md`. Restart Claude Code (or start a new session) and the skills appear in its available-skills list.

### Usage

Skills load automatically: each skill's frontmatter `description` tells Claude when to activate it (e.g. any bug report triggers `debugging-playbook`; "review this PR" triggers `code-review-playbook`). No invocation syntax is required, though you can ask for one explicitly ("use the campaign-planning skill to break this down").

Start by reading [`skills/LIBRARY.md`](skills/LIBRARY.md) — its §2 decision tree is the map of the whole library.

### How Claude loads skills

Claude Code uses progressive disclosure: at session start only each skill's name and description enter the context (~a sentence per skill); a skill's full body loads only when its triggers match the task. This is why 26 skills cost almost nothing until one is needed, and why the frontmatter descriptions are written as precise trigger specifications rather than summaries.

## Customization

- **Repository Examples are replaceable.** They cite the original author's local projects as dated case studies. They degrade gracefully if those repos are absent — but the highest-value customization is replacing them with incidents from *your* codebase, following the same format (exact commands, commit hashes, date stamps).
- **Doctrine is adjustable at one seam.** The proportionality/minimalism doctrine is concentrated in `engineering-minimalism` and referenced elsewhere; teams with different norms adjust there.
- **Add skills, don't fork them.** The extension protocol in LIBRARY.md §5 keeps additions consistent: check the concept-ownership map first, extend an existing owner where one exists, create a new skill only for a genuinely distinct discipline.

## Maintenance philosophy

Documentation is a cache of the truth, and caches go stale. Every skill therefore carries:

- date stamps on all volatile claims,
- exact **re-verification commands** for every repository-specific fact,
- a **likely-to-drift** list, and
- a maintenance checklist.

The library-wide protocol (single-owner rule, duplication response, quarterly sweep) is LIBRARY.md §5. The library applies its own `documentation-practices` skill to itself.

## Versioning

Semantic versioning on the library as a whole:

- **Patch** — factual corrections, re-stamped examples, fixed commands
- **Minor** — new skills, new sections in existing skills (additive only)
- **Major** — any change to an existing skill's trigger description, name, or ownership assignment (these are the library's public API; consumers' learned routing depends on them)

Skill names and frontmatter descriptions are treated as stable interfaces and are never changed casually.

## Roadmap

Intentionally out of scope for v1.0, recorded in LIBRARY.md §6 with ownership notes: `ci-adoption`, `data-engineering`, `incident-response`, `concurrency-and-distributed-systems`, `frontend-engineering`, `team-collaboration`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The short version: consult the concept-ownership map before writing anything; extend before creating; every repository-specific claim needs a source, a date, and a re-verification command; never present an assumption as a fact.

## Acknowledgements

Built with Claude Code using a multi-agent authoring and review pipeline (parallel investigation of seven real codebases, parallel skill authoring, three independent review lenses, and a final consistency pass). The documentation-type taxonomy in `documentation-practices` follows the Diátaxis framework. The skill format follows Anthropic's [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills) specification.

## License

[MIT](LICENSE)
