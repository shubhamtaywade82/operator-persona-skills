# Installation

Copy either skill directory into the skills discovery directory supported by your agent.

Common locations include:

- Codex and compatible runtimes: `.agents/skills/<skill-name>/`
- Claude Code: `.claude/skills/<skill-name>/` (project level) or `~/.claude/skills/<skill-name>/` (personal, applies across projects)
- GitHub Copilot: `.github/skills/<skill-name>/`

Confirm the exact discovery path and activation behavior for the runtime and version in use.

## Install one skill

Copy `hyper-efficient-operator/` or `operator-stoic-scientist/` intact. Do not copy only the `SKILL.md`; its reference links point to files under `references/`.

## Install both

Copy both directories into the same supported skills directory. Their names are distinct and their instructions are intentionally independent.

## Make a persona persistent

Agent Skills are normally activated when a task matches their description. To use one as the default persona across every interaction, configure your agent to load the chosen `SKILL.md` at session start or incorporate its concise operating rules into the agent's always-on system/developer instructions.

Do not assume that installing a skill makes it active in every conversation.

## Validation

Validation runs from the companion TypeScript infrastructure project, `agent-skill-infra`, which is kept separate from this package so the skills remain pure Markdown + YAML, independent of any runtime language:

```bash
cd agent-skill-infra && npm ci && npm run build
node dist/cli.js validate path/to/operator-persona-skills --strict
```

Two validation tiers:

- **Spec conformance** (always errors): SKILL.md frontmatter, name/description constraints, reference links resolving to files inside the skill directory (traversal and absolute paths rejected).
- **Persona-package policy** (warnings by default; errors with `--strict`): version lockstep across CHANGELOG, README, and skill metadata; required package files; the under-500-line recommendation; orphan references; whitespace hygiene.

The CLI also provides `list` (discovery), `show` (SKILL.md body and reference content), `route` (advisory persona selection), and `eval` (routing evaluation set).

The official reference validator is:

```bash
skills-ref validate ./hyper-efficient-operator
skills-ref validate ./operator-stoic-scientist
```

The `skills-ref` command was not run in this build environment unless independently available in your environment.

### CI check

`agent-skill-infra` is a separate repository from this package. Two supported layouts:

**Option A — monorepo (both projects as siblings in one checkout):**

```yaml
name: validate-skills
on: [push, pull_request]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "22"
      - run: |
          test -d agent-skill-infra && test -d operator-persona-skills
          cd agent-skill-infra
          npm ci
          npm run build
          npm test
          node dist/cli.js validate ../operator-persona-skills --strict
          node dist/cli.js eval evals/routing-cases.json
```

**Option B — separate repositories (explicit second checkout):**

```yaml
name: validate-skills
on: [push, pull_request]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4           # this repository (operator-persona-skills)
      - uses: actions/checkout@v4           # the separate infra repository
        with:
          repository: <your-org>/agent-skill-infra
          ref: main
          path: agent-skill-infra
      - uses: actions/setup-node@v4
        with:
          node-version: "22"
      - run: |
          cd agent-skill-infra
          npm ci
          npm run build
          npm test
          node dist/cli.js validate ../operator-persona-skills --strict
          node dist/cli.js eval evals/routing-cases.json
```

Prefer `npm ci` over `npm install` in CI because a lockfile is present.
