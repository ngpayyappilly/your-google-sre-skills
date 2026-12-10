# your-google-sre-skills

A Claude skill with 57 practical Site Reliability Engineering playbooks. Ask Claude about SLOs, alerting, incidents, postmortems, resilience, capacity, releases, security recovery, AI-assisted operations, or building an SRE team, and it follows a structured workflow and produces a ready-to-use deliverable.

The playbooks are original text informed by Google's public SRE books (see `skills/google-sre-skills/sources.md`). This is an independent project, not affiliated with or endorsed by Google.

## What you get

- **57 playbooks** in seven groups: measure, respond, design, delivery, security, modern, teams.
- **Foundations:** evidence and tool-handling rules and signal-aware telemetry analysis, used by the playbooks.
- **Worked examples** (7), **JSON schemas** (2), a **source map**, a machine-readable **catalog**, and **test prompts** with pass criteria.
- **8 templates:** SLO document, error budget policy, incident state, postmortem, on-call handoff, design worksheet, launch checklist, chaos experiment plan.
- **Learning paths:** aspiring, practitioner, leader.
- **Built-in guardrails:** asks for missing inputs instead of inventing them, mitigates before investigating, keeps chaos work to planning only, and keeps humans in charge of irreversible actions.

## Install

**Claude.ai / Desktop:** Settings, Capabilities, Skills, upload `dist/google-sre-skills.zip`.

**Claude Code plugin:**
```text
/plugin marketplace add ngpayyappilly/your-google-sre-skills
/plugin install google-sre-skills@your-google-sre-skills
```

**Claude Code manual:** copy `skills/google-sre-skills/` into `~/.claude/skills/` or a project's `.claude/skills/`.

Then see [`docs/USAGE.md`](docs/USAGE.md).

## Layout

```text
skills/google-sre-skills/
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
dist/             zip for upload
docs/USAGE.md     user guide
```

Rebuild the zip after edits: `cd skills && zip -r ../dist/google-sre-skills.zip google-sre-skills`

## License

MIT. See `LICENSE`.
