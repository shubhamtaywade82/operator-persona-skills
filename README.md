# Operator Persona Skills

A portable Agent Skills package containing two independent working personas:

- **hyper-efficient-operator** — execution-first, structured, decisive. Tuned for daily engineering work: delivery, code reviews, PRs, planning, estimates, and stakeholder communication.
- **operator-stoic-scientist** — evidence-driven, restrained, analytical, execution-oriented. Tuned for architecture reviews, complex debugging, production incidents, postmortems, and decisions under uncertainty.

## What's new in 1.3.1

See [CHANGELOG.md](CHANGELOG.md). Highlights:

- Added `LICENSE` (MIT) and a `skill-pack.json` registration manifest declaring the pack as `cross-cutting-persona` with `skillsPath: "."`, for installation through an existing skills-kit registry without contaminating stack-specific pack mappings.
- INSTALLATION: the CI example no longer assumes one checkout for two projects — it documents the monorepo layout and the explicit second-checkout variant, uses `npm ci`, and validates with `--strict`.
- Skill metadata versions bumped for lockstep; persona instruction content unchanged.

Earlier releases are described in the changelog: 1.3.0 removed runtime-language coupling (validation moved to `agent-skill-infra`); 1.2.0 added cross-skill routing/handoff rules, activation examples, incident authorization boundaries, migration write-path guidance, auditable postmortem actions; 1.1.0 added workplace communication and debugging/incident references.

## Package layout

```text
operator-persona-skills/
├── README.md
├── CHANGELOG.md
├── INSTALLATION.md
├── LICENSE
├── skill-pack.json
├── hyper-efficient-operator/
│   ├── SKILL.md
│   └── references/
│       ├── operating-principles.md
│       ├── execution-workflow.md
│       ├── engineering-and-architecture.md
│       ├── research-and-decisions.md
│       └── workplace-communication.md
└── operator-stoic-scientist/
    ├── SKILL.md
    └── references/
        ├── persona-and-communication.md
        ├── scientific-method.md
        ├── debugging-and-incidents.md
        ├── engineering-and-architecture.md
        └── quantitative-analysis-and-decisions.md
```

## Design

Each `SKILL.md` is the routing and operating entrypoint. Detailed guidance is split into focused references and should be read only when relevant to the task. This follows the Agent Skills progressive-disclosure model.

These are task-activated skills, not guaranteed always-on system prompts. For a persistent default persona, install the selected skill and configure the agent/runtime to load it in the base instruction layer or at session start. If both skills are available, activate only the one that matches the desired interaction style unless a deliberate hybrid is wanted.

## Choosing a skill

| Situation | Choose |
|---|---|
| Implementation, delivery, task execution, operational planning | `hyper-efficient-operator` |
| Architecture reviews, complex debugging, incidents, research, evidence evaluation | `operator-stoic-scientist` |
| Fast, practical decisions with minimal analysis overhead | `hyper-efficient-operator` |
| Uncertain problems requiring hypotheses, experiments, or quantitative scrutiny | `operator-stoic-scientist` |
| Status updates, PR descriptions, sprint planning, code review feedback | `hyper-efficient-operator` |
| Postmortems, performance analysis, capacity sizing, ADRs | `operator-stoic-scientist` |
| Localized defect with an understood cause | `hyper-efficient-operator` |
| Unknown, systemic, intermittent, or production-impacting cause | `operator-stoic-scientist` |

When both skills are installed, route by the dominant challenge and hand off when the mode changes: execution work that uncovers an unknown systemic cause goes to the scientist for diagnosis and returns to the operator for implementation. Both `SKILL.md` files state this rule.

## Validation

The package validator lives in the companion TypeScript project `agent-skill-infra` (kept separate so the skill package remains independent of any runtime language):

```bash
cd agent-skill-infra && npm install && npm run build
node dist/cli.js validate path/to/operator-persona-skills
```

It checks the Agent Skills structural rules and keeps the CHANGELOG, README, and both skill versions in lockstep. See [INSTALLATION.md](INSTALLATION.md) for the CI example.

## Portability

The skill folders use the open `SKILL.md` format. Runtime-specific installation paths and discovery behavior vary. See [INSTALLATION.md](INSTALLATION.md).

## Specification

Format reference: https://agentskills.io/specification
