# Changelog

All notable changes to this library are documented here. Versioning follows the policy in [README.md § Versioning](README.md#versioning): skill names and trigger descriptions are stable interfaces; changing them is a major version.

## [1.0.0] — 2026-07-06

Initial public release: 26 skills plus the `LIBRARY.md` entry point.

### The library

- **Repository & Discovery (4):** codebase-onboarding, failure-archaeology, architecture-analysis, research-methodology
- **Development (7):** change-control, debugging-playbook, validation-and-testing, documentation-practices, configuration-management, dependency-management, build-and-release
- **Architecture & Design (4):** system-design, api-and-interface-design, refactoring-playbook, engineering-minimalism
- **Quality (4):** code-review-playbook, performance-engineering, observability-and-diagnostics, security-review-playbook
- **Research & Reasoning (2):** proof-and-analysis, campaign-planning
- **AI Engineering (5):** llm-system-design, llm-integration-reliability, agent-engineering, evaluation-frameworks, prompt-and-context-engineering
- **LIBRARY.md:** categorized inventory, task→skill decision tree, prerequisite graph, concept-ownership map (one canonical owner per engineering concept), maintenance guide, out-of-scope roadmap

### Provenance

- Methodology grounded in a multi-repository investigation (seven real codebases); repository-specific facts confined to dated, re-verifiable **Repository Examples** and **Provenance & Maintenance** sections
- Authored in two waves (2026-07-04/05 and 2026-07-06) through a multi-agent pipeline: parallel investigation, parallel authoring against a shared format specification, three independent review lenses (factual accuracy, engineering doctrine, reusability), and a final library-wide consistency pass
- All blocking and important review findings resolved prior to release, including: a secrets-leaking scan command, a test-count doctrine contradiction, unattributed doctrine preambles, two concept-ownership ambiguities, and a runner-specific flag presented as generic

### Notes for consumers

- Local filesystem paths in examples are written as `~/...` and reference the original author's projects; they are illustrative case studies and safe to replace with your own (see README § Customization)
- Two skills honestly declare thin repository evidence (performance-engineering, evaluation-frameworks) and provide Validation Exercises in place of full case studies
