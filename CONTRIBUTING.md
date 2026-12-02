# Contributing to ThermoLink

This public repository is a four-student academic workspace, with AI-assisted contributions. Work in English; keep course submission requirements separate.

## Workflow
1. Read README.md, AGENTS.md, the status, scope and working agreement.
2. Select a bounded question or open an issue; check existing issues and active PRs to avoid duplicate work.
3. Create a topic branch from the latest main (e.g. docs/cooling-scope or research/radio-comparison). Do not commit implementation during P0.
4. Produce a small, reviewable change. Keep proposals separate from accepted decisions. Use SI units, consistent identifiers and reproducible calculations.
5. Open a PR referencing the issue. Include purpose, affected requirements, sources, assumptions, alternatives, checks and unresolved items. A human teammate reviews before merge; scope or architecture changes require recorded team approval.
6. Reconcile conflicting edits explicitly, update the status and decision register if applicable, and leave a handoff.

Suggested commit prefixes: docs:, research:, design:, test: (future phase), feat: (future phase). Avoid combining unrelated changes.

## Documentation quality
Use Markdown and Mermaid for editable conceptual figures. Label conceptual diagrams and simulated values. Cite official datasheets/specifications, not unsupported marketing comparisons. Do not paste copyrighted course materials or upload private reports without permission. Do not commit tokens, passwords, join keys, personal information or plant-specific diagrams.

For a proposed experiment give the baseline, independent variables, controls, sample count, metric definition, acceptance threshold (provisional until approved) and limitations. Report raw/processed results separately when experiments actually occur.

See the [working agreement](docs/agreements/WORKING_AGREEMENT.md) and [decision process](docs/decisions/README.md). These are proposed collaboration rules for team ratification, not enforced GitHub branch protection.
