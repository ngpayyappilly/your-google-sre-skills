# your-google-sre-skills

A Claude skill with 57 practical Site Reliability Engineering playbooks. Ask Claude about SLOs, alerting, incidents, postmortems, resilience, capacity, releases, security recovery, AI-assisted operations, or building an SRE team, and it follows a structured workflow and produces a ready-to-use deliverable.

The playbooks are original text informed by Google's public SRE books (see `skills/sre-playbooks/sources.md`). This is an independent project, not affiliated with or endorsed by Google.

## What you get

- **57 playbooks** in seven groups: measure, respond, design, delivery, security, modern, teams.
- **Foundations:** evidence and tool-handling rules and signal-aware telemetry analysis, used by the playbooks.
- **Worked examples** (7), **JSON schemas** (2), a **source map**, a machine-readable **catalog**, and **test prompts** with pass criteria.
- **8 templates:** SLO document, error budget policy, incident state, postmortem, on-call handoff, design worksheet, launch checklist, chaos experiment plan.
- **Learning paths:** aspiring, practitioner, leader.
- **Built-in guardrails:** asks for missing inputs instead of inventing them, mitigates before investigating, keeps chaos work to planning only, and keeps humans in charge of irreversible actions.

## Install

**Claude Code, one step** (v2.1.275 or later):
```text
/plugin install sre-playbooks --marketplace ngpayyappilly/your-google-sre-skills
```

**Claude Code, two steps:**
```text
/plugin marketplace add ngpayyappilly/your-google-sre-skills
/plugin install sre-playbooks@ngpayyappilly-sre
```

**Claude.ai / Desktop (upload a skill):** zip the skill folder and upload it under Settings, Capabilities, Skills:
```bash
cd plugins/sre-playbooks/skills && zip -r sre-playbooks.zip sre-playbooks
```

**Manual:** copy `plugins/sre-playbooks/skills/sre-playbooks/` into `~/.claude/skills/` or a project's `.claude/skills/`.

Then see [`docs/USAGE.md`](docs/USAGE.md).

## Layout

```text
skills/sre-playbooks/
  SKILL.md        router: index, working rules, chains
  playbooks/      57 playbooks by group
  foundations/    evidence rules, telemetry analysis
  examples/       worked examples
  schemas/        JSON Schemas
  evals/          test prompts
  templates/      8 fill-in documents
  catalog.json    machine index
  source-map.md   chapters to playbooks
  learning/       curricula
  sources.md      public references
.claude-plugin/   plugin and marketplace manifests
evals/            plugin eval cases (claude plugin eval)
assets/icon.png   listing icon
PRIVACY.md        privacy statement
docs/USAGE.md     user guide
```

Validate before releasing (from the repository root): `claude plugin validate plugins/sre-playbooks --strict` and `claude plugin validate . --strict`. Run the eval suite with `claude plugin eval .`. Bump `version` in `.claude-plugin/plugin.json` and `marketplace.json` on every release.

## License

MIT. See `LICENSE`.
