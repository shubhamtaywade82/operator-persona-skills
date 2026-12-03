# Changelog

## 1.3.1 — 2026-12-03

Registration and CI-correctness release (addresses the external review's F-06 and F-07).

### Added

- `LICENSE` (MIT, "The operator-persona-skills authors") so kit registries can read an explicit license instead of assuming one.
- `skill-pack.json` registration manifest: `kind: "cross-cutting-persona"`, `skillsPath: "."` (matches the root-level skill layout), `license: "MIT"`, skill list, and an `advisoryOnly` routing note stating that persona selection must not gate or alter deterministic SDLC phases, verification outcomes, execution permissions, or approval requirements.

### Changed

- INSTALLATION: validation and the CI examples now use `npm ci`, `--strict` validation, and `npm test`; two checkout layouts are documented (monorepo siblings, or an explicit second `actions/checkout` for separate repositories) instead of assuming both projects share one checkout.
- Skill metadata versions bumped to 1.3.1 for package lockstep; persona instruction content unchanged.

## 1.3.0 — 2026-12-03

Language-independence release: the skill specification is now fully decoupled from runtime implementation languages.

### Changed

- Validation moved out of the skill package into the companion TypeScript infrastructure project `agent-skill-infra` (loader, validator, router, evaluator). `validate.py` removed; the package contains only Markdown + YAML and is consumable by any compatible agent runtime regardless of implementation language.
- README and INSTALLATION updated: validation and the CI example now run through `agent-skill-infra` (Node); a routing evaluation set (`eval`) is included in the CI gate.
- Skill metadata versions bumped to 1.3.0 for package lockstep; instruction content is unchanged.

## 1.2.0 — 2026-12-03

Addresses the external v1.1.0 review (GO verdict, P2 recommendations P2-01 through P2-05).

### Added

- Cross-skill routing and handoff rule in both `SKILL.md` files: route by dominant challenge, switch to `operator-stoic-scientist` for unknown systemic causes, return to `hyper-efficient-operator` for implementation and delivery (P2-01).
- Activation examples in both `SKILL.md` files to make skill selection unambiguous.
- Package-level `validate.py`: Agent Skills structural checks plus a version-lockstep check requiring the CHANGELOG head version, the README "What's new" heading, and both skill metadata versions to match.
- CI workflow example for the validator in INSTALLATION.md.

### Changed

- Operator description now bounds its debugging scope to localized defects with an understood or quickly identifiable cause; unknown, systemic, intermittent, or production-impacting defects route to `operator-stoic-scientist` (P2-05).
- Production incident guidance now states an explicit authorization boundary: act only within pre-authorized incident permissions; otherwise escalate with a recommended mitigation (P2-02).
- Migration guidance in both engineering references now distinguishes single write path, dual-write, dual-read, and backfill; requires a declared authoritative write path, idempotent order-safe mirror writes, and reconciliation-based divergence detection (P2-03).
- Postmortem action items now require a measurable verification signal (alert configured, metric threshold held, or CI check) in addition to owner and date (P2-04).
- README: routing table extended with the known-defect/unknown-cause boundary and a handoff note; new Validation section.

## 1.1.0 — 2026-12-03

### Added

- `hyper-efficient-operator/references/workplace-communication.md`: standups, status updates, PR descriptions, code review feedback, meeting notes, estimates in conversation, pushback, escalation, async writing.
- `operator-stoic-scientist/references/debugging-and-incidents.md`: systematic debugging loop, production incident response, blameless postmortems, performance analysis.
- `CHANGELOG.md`.

### Changed

- Both `SKILL.md` descriptions extended with code review, pull request, sprint planning, estimation, incident, postmortem, and performance triggers.
- Both `SKILL.md` files bumped to version 1.1.0; operator mission now explicitly favors reviewable increments.
- Operator: execution hygiene (timeboxing, no gold-plating, revertibility) in operating principles; increment discipline in execution workflow; fullstack delivery checklist (migrations, API contracts, server-side validation, observability, rollback, secrets) in engineering; estimation discipline in research and decisions.
- Scientist: design review questions and expand/contract migration safety in engineering; computational discipline and capacity back-of-envelope rules in quantitative analysis; meetings conduct in persona and communication; one-variable-at-a-time experimental discipline in scientific method.
- README: updated layout, skill-selection table, and what's-new section; INSTALLATION: added personal-level (`~/.claude/skills/`) path.

### Fixed

- Title inconsistency: `Operator–Stoic Scientist` (en dash) normalized to `Operator-Stoic Scientist` to match the skill name and frontmatter persona.
