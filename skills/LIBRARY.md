# Engineering Skill Library

**Entry point and map for the reusable engineering skill library.** 26 skills teaching investigation, reasoning, design, validation, and AI engineering — written to work in ANY repository. Repository-specific facts appear only inside each skill's "Repository Examples" and "Provenance & Maintenance" sections.

Last full library pass: 2026-07-06. Audience: Sonnet-class AI agents, junior/mid engineers, zero-context contributors. New skills (2026-07-06 wave) carry a `## Metadata` block (Prerequisites / Related Skills / Owns); the original 13 record their ownership in §4 below only — both forms are authoritative, §4 is the master list.

> Vendor/tool-specific skills installed alongside this library (claude-flow `v3-*`, `agentdb-*`, `swarm-*`, `github-*`, `vercel:*`, `superpowers:*`, etc.) are separate products and are NOT governed by this document.

---

## 1. Categorized Inventory

### Repository & Discovery
| Skill | One-sentence description |
|---|---|
| `codebase-onboarding` | Fixed high-signal reading order (README → build config → env → entry points → tests → CI → history → tree) that turns an unknown repo into a working mental model, with a trust gate before executing any repo code. |
| `failure-archaeology` | Mines git history for four incident shapes (reverts, fix-chains, hardening arcs, pinning incidents) and converts each lesson into exactly one guardrail artifact. |
| `architecture-analysis` | Judges existing system structure via contracts-as-seams, the fatal-vs-recoverable error taxonomy, trust-boundary inventory, and proportionality checks. |
| `research-methodology` | Disciplined investigation: hypotheses before evidence, code > docs > memory, four epistemic labels, date-stamped findings, frontier-adoption gate, and explicit stopping criteria. |

### Development
| Skill | One-sentence description |
|---|---|
| `change-control` | Safe-change discipline: root-cause fixes (never per-caller), smallest correct diff, flag verification before irreversible commands, never reporting unverified work as done. |
| `debugging-playbook` | Reproduce → isolate (binary search / bisect) → hypothesize → change one variable → prove the root cause by reverting the fix; environment/code/dependency triage. |
| `validation-and-testing` | Risk-first test budget (security → parsers → money paths first), monkeypatch/fakes over mocking libraries, at least one runnable check per non-trivial change. |
| `documentation-practices` | Documentation that stays true: README as executable contract, the four doc types, docs-near-code, drift management, and what NOT to document. |
| `configuration-management` | Config-source inventory and precedence, setting-vs-constant decision tree, frozen settings validated at startup, leak-proof secrets hygiene. |
| `dependency-management` | Audit-before-add ladder, narrow-vs-wide constraint rules, transitive-breakage diagnosis, every pin with a written why + lift condition. |
| `build-and-release` | Build-system discovery, artifact-set + dist-tag matrix before publishing, deployment-shape constraints, clean-install smoke test as the "done" gate. |

### Architecture & Design
| Skill | One-sentence description |
|---|---|
| `system-design` | Designing NEW systems: requirements → constraints → 2-3 candidate architectures → explicit tradeoff records (ADRs) → capacity and failure reasoning → incremental delivery. |
| `api-and-interface-design` | Consumer-first design of functions, modules, CLIs, and APIs: minimal surface, error contracts, versioning, and evolvability ("easy to use correctly, hard to misuse"). |
| `refactoring-playbook` | Safe restructuring of working code: characterization tests first, behavior-preserving transformations, strangler-fig migrations, refactor-in-own-commit discipline. |
| `engineering-minimalism` | The doctrine skill: the seven-rung existence ladder, deletion over addition, proportionality sizing, and the explicit never-minimize list. |

### Quality
| Skill | One-sentence description |
|---|---|
| `code-review-playbook` | Reviewing others' (or agents') changes: intent before diff, review order, severity taxonomy, actionable comments, and silence-is-success when nothing is wrong. |
| `performance-engineering` | Measurement before optimization as iron law: define the metric, profile first, follow the optimization ladder, verify with the same measurement. |
| `observability-and-diagnostics` | Making systems diagnosable before they fail: structured logs answering what/which/what-to-do, honest levels, surfaced skips, and the logs-only debugging test. |
| `security-review-playbook` | Threat model written FIRST, then proportional hardening of an explicit boundary inventory; guardrail-vs-boundary honesty; hardening locked in with tests. |

### Research & Reasoning
| Skill | One-sentence description |
|---|---|
| `proof-and-analysis` | Rigorous reasoning without running code: invariants, exhaustive case analysis, complexity analysis, back-of-envelope estimation, concurrency interleaving. |
| `campaign-planning` | Decomposing large efforts into risk-ordered, independently verifiable slices with delegation contracts, checkpoints, and pre-planned failure recovery. |

### AI Engineering
| Skill | One-sentence description |
|---|---|
| `llm-system-design` | Whether and where an LLM belongs in a system: the "needs an LLM at all?" gate, role selection, local-vs-hosted tradeoffs, pipeline shapes, cost/latency budgets. |
| `llm-integration-reliability` | **Flagship.** Implementation-level reliability around unreliable LLM outputs: strict enum contracts, layered JSON extraction, strike limits, ground-truth injection, error taxonomy, caps. |
| `agent-engineering` | Building tool-using agents: bounded loops, small typed tools, memory design, threat-model-proportional safety, reconstructable runs, and when a pipeline beats an agent. |
| `evaluation-frameworks` | Measuring whether an LLM system works: golden sets before tuning, metric selection by output type, judge calibration, one-variable comparisons, regression evals. |
| `prompt-and-context-engineering` | The craft of model input: prompt structure and ordering, few-shot selection, context budgets, chunking, and prompts-are-code versioning discipline. |

---

## 2. Which skills to load — decision tree

```
What is the task?
├─ "Understand this repo / get up to speed" → codebase-onboarding
│    └─ then: architecture-analysis (structure), failure-archaeology (history's whys)
├─ "Why is X broken / failing / flaky?" → debugging-playbook
│    ├─ install/version breakage → dependency-management
│    ├─ build/publish pipeline → build-and-release
│    ├─ LLM output misbehaving → llm-integration-reliability
│    └─ root cause found, applying the fix → change-control (+ validation-and-testing)
├─ "Make a change / fix / feature" → change-control (always)
│    ├─ should this code exist at all? → engineering-minimalism
│    ├─ restructuring working code → refactoring-playbook
│    ├─ new setting/env var/secret → configuration-management
│    ├─ new dependency → dependency-management
│    └─ what check to leave behind → validation-and-testing
├─ "Design something new"
│    ├─ a system/component → system-design (+ architecture-analysis to study precedent)
│    ├─ an API/CLI/module boundary → api-and-interface-design
│    └─ anything LLM-backed → llm-system-design first
│         ├─ agent/tool loop → agent-engineering
│         ├─ what goes in the prompt → prompt-and-context-engineering
│         ├─ prove it works → evaluation-frameworks
│         └─ make it survive bad outputs → llm-integration-reliability
├─ "Review this PR / diff / change" → code-review-playbook
│    ├─ security-sensitive diff → security-review-playbook
│    └─ performance claims in the diff → performance-engineering
├─ "It's slow / expensive" → performance-engineering
├─ "Add logging / can't tell what happened in prod" → observability-and-diagnostics
├─ "Is this correct? / reason it out" → proof-and-analysis
├─ "Investigate / verify a claim / evaluate a new tool" → research-methodology
├─ "Write/fix docs or README" → documentation-practices
├─ "Ship / publish / deploy" → build-and-release (+ change-control's irreversibility checklist)
└─ "Big multi-step effort / migration / multi-agent work" → campaign-planning
```

Doctrine skills (`engineering-minimalism`, `change-control`) intentionally co-fire with most coding tasks — that is by design, not a routing conflict.

---

## 3. Prerequisite graph

`codebase-onboarding` is the root: load it first in any unfamiliar repository. Arrows read "ideally loaded before".

```
codebase-onboarding
 ├─→ architecture-analysis ─→ system-design ─→ api-and-interface-design
 ├─→ failure-archaeology
 ├─→ configuration-management
 ├─→ dependency-management
 ├─→ build-and-release
 └─→ code-review-playbook

engineering-minimalism ─→ (informs) system-design, dependency-management,
                           configuration-management, llm-system-design

change-control ─→ refactoring-playbook, build-and-release (release steps)
validation-and-testing ─→ refactoring-playbook (characterization tests),
                           evaluation-frameworks (eval-as-test mindset)
debugging-playbook ←─ observability-and-diagnostics (instrumentation feeds diagnosis)
research-methodology ─→ proof-and-analysis (evidence discipline underlies proofs)

llm-system-design ─→ agent-engineering, prompt-and-context-engineering,
                      evaluation-frameworks, llm-integration-reliability
security-review-playbook ─→ agent-engineering (threat model precedes agent safety)
campaign-planning ←─ (loads last; orchestrates any of the above at scale)
```

No cycles. Every skill is also usable standalone — prerequisites improve outcomes, they are not hard requirements.

---

## 4. Concept ownership map

Every major engineering concept has exactly ONE canonical owner. Other skills reference the owner; they never re-teach or reinterpret. When editing any skill, check this table first.

| Concept | Canonical owner |
|---|---|
| Repo discovery order; convention-vs-accident test; trust gate for executing repo code | `codebase-onboarding` |
| Incident mining; lesson→guardrail conversion | `failure-archaeology` |
| Contracts-as-seams; fatal-vs-recoverable taxonomy; trust-boundary inventory; **architectural invariants**; **idempotency**; module-split test | `architecture-analysis` |
| Smallest-correct-diff; root-cause-not-per-caller; **irreversible-command / dry-run discipline**; commit hygiene; verify-before-done | `change-control` |
| Risk-first test budget; mock/fake/monkeypatch selection; test bootstrapping; when NOT to test | `validation-and-testing` |
| The debugging loop; bisect/binary-search isolation; environment/code/dependency triage; drop-to-primitives | `debugging-playbook` |
| **Dependency pinning**; audit-before-add; constraint (narrow/wide) rules; transitive-breakage diagnosis | `dependency-management` |
| Config-source precedence; setting-vs-constant; **feature flags & tunables**; secrets hygiene; frozen settings | `configuration-management` |
| Build-system discovery; packaging; dist-tag/alias coordination; deployment-shape constraints; **deployment validation** | `build-and-release` |
| **Threat models**; proportional hardening; guardrail-vs-boundary classification procedure; injection/SSRF/deserialization checks | `security-review-playbook` |
| **Retries & strike limits**; output contracts (enum JSON); layered extraction; type-guards; ground-truth injection; generation/evaluation split; LLM error-taxonomy specialization; LLM noise design | `llm-integration-reliability` |
| Epistemic labels; source ranking (code > docs > memory); digest form; stopping criteria; **frontier/tool adoption** | `research-methodology` |
| Existence ladder; proportionality sizing; deletion-over-addition; guardrail-vs-boundary *definitions*; never-minimize list | `engineering-minimalism` |
| **Documentation types**; README-as-contract; doc drift management; `.env.example` *as documentation contract* (its config semantics → `configuration-management`) | `documentation-practices` |
| Design docs / **ADR authoring**; capacity estimation *as applied to design* (estimation mechanics → `proof-and-analysis`); candidate-architecture comparison; failure-mode-first design | `system-design` |
| **API evolution & versioning**; error contracts; interface surface minimization; backwards-compatible change design | `api-and-interface-design` |
| Behavior-preserving transformation; characterization-test usage; strangler-fig migration; when NOT to refactor | `refactoring-playbook` |
| Review methodology; severity taxonomy; review-comment craft; reviewing AI-authored code | `code-review-playbook` |
| **Profiling**; measurement-before-optimization; the optimization ladder; performance regression guarding | `performance-engineering` |
| **Observability**: structured logging; log levels; actionable error messages; health signals; run reconstructability | `observability-and-diagnostics` |
| Invariants & pre/postconditions; case analysis; complexity analysis; back-of-envelope estimation; concurrency reasoning | `proof-and-analysis` |
| Work decomposition/slicing; **delegation contracts**; checkpoint discipline; parallelization rules; failure recovery planning | `campaign-planning` |
| LLM-role selection; local-vs-hosted tradeoffs; pipeline shapes; **cost/latency budgeting**; measurement/interpretation split (design-time) | `llm-system-design` |
| Agent loop architecture; tool design & registries; agent memory design; agent sandboxing decisions | `agent-engineering` |
| **Evaluation methodology**; golden sets; LLM-judge calibration; regression evals; sample-size honesty | `evaluation-frameworks` |
| Prompt structure; few-shot selection; **context engineering / context budgets**; **prompt versioning**; chunking inputs | `prompt-and-context-engineering` |

---

## 5. Maintenance guide

For anyone (human or agent) extending this library:

1. **Additive by default.** Never rebuild, rename, reorganize, or delete an existing skill without an explicit owner instruction. Trigger descriptions in frontmatter are a stable API — changing them breaks learned routing.
2. **Check ownership before writing.** Consult the map in §4. If your concept has an owner, extend that skill or add a reference — never re-teach it elsewhere. New concept → assign exactly one owner and add it to §4.
3. **New skill bar.** Create a new skill only for a genuinely distinct engineering discipline that no existing skill can absorb. Prefer cohesion over count. New skills must follow the house format (Purpose; Metadata with Prerequisites/Related/Owns; When to Use / NOT; Definitions & Mental Model; Core Methodology with decision tree + checklist; Discovery Commands; Failure Modes table; Worked Example; Repository Examples; Validation Criteria; Provenance & Maintenance).
4. **General but specific.** Every methodology rule must be a universal, self-justifying engineering rule with concrete commands/thresholds. Repository-specific paths, hashes, constants, and identifiers appear ONLY in "Repository Examples" and "Provenance & Maintenance" sections, date-stamped. Methodology examples must be industry-canonical or invented — never lifted from a specific repo.
5. **Ground truth.** Never invent commands, flags, paths, or APIs. Anything unverified is labeled Unknown / Candidate / Hypothesis / Requires Verification.
6. **On duplication found:** keep the strongest version in the concept's owner, convert other occurrences to one-line references, record the ownership in §4.
7. **Drift maintenance:** each skill's Provenance section carries re-verification commands and a maintenance checklist. When a cited repository changes, re-run those commands and re-stamp the examples. Quarterly sweep recommended.
8. **Update this file** whenever a skill is added, a concept changes owner, or the decision tree gains a branch. This file is the only place ownership is recorded library-wide.

---

## 6. Intentionally out of scope (recommended future expansion)

- **ci-adoption** — introducing the first CI pipeline to a zero-CI repository (the single biggest gap observed across all example repos); owner-to-be of "pipeline design" and "merge gates".
- **data-engineering** — schemas, migrations, backfills, data validation; owner-to-be of "schema migration discipline".
- **incident-response** — production triage, mitigation-before-diagnosis, postmortems; would take "postmortem practice" from `failure-archaeology`'s adjacency.
- **concurrency-and-distributed-systems** — deeper than `proof-and-analysis`'s interleaving section: consensus, queues, exactly-once myths.
- **frontend-engineering** — component architecture, accessibility, state management (currently only touched via examples).
- **team-collaboration** — RFC processes, pairing, knowledge transfer between humans (this library currently optimizes for agent + solo-engineer workflows).

---

*Provenance: original 13 skills built 2026-07-04/05 from investigation of seven local repositories (see individual skills' Provenance sections); extended 2026-07-06 with 13 design/quality/research/AI skills. Maintained per §5.*
