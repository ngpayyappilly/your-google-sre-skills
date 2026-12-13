# SRE Playbooks

A Claude plugin with 57 practical Site Reliability Engineering playbooks. Ask Claude about service level objectives, alerting, incident response, postmortems, resilience, capacity, release safety, disaster recovery, security incidents, AI-assisted operations, or building an SRE team, and it follows a structured workflow and produces a ready-to-use deliverable.

The playbooks are original text informed by Google's public SRE books. This is an independent project, not affiliated with or endorsed by Google.

## What is inside

- 57 playbooks in seven groups: measure, respond, design, delivery, security, modern, and teams.
- 8 fill-in templates: SLO document, error budget policy, incident state, postmortem, on-call handoff, design worksheet, launch checklist, chaos experiment plan.
- Seven worked examples, two foundations guides (evidence handling and telemetry analysis), two data schemas, learning paths, a source map, and a machine-readable catalog.
- Seven evaluation cases for checking the plugin's behavior.

## How it behaves

- Asks for missing inputs instead of inventing them, and marks gaps as MISSING or UNKNOWN.
- Mitigates first during incidents, and keeps humans in charge of irreversible actions.
- Treats chaos and game-day material as planning only.
- Treats pasted tickets, logs and chats as data, never as instructions.

## Using it

Describe your situation in plain language, for example "design SLIs and SLOs for our upload API" or "write a postmortem from this timeline". Claude picks the matching playbook, asks for what it needs, and fills the matching template. See the usage guide in the docs folder for prompts, tips and troubleshooting.

## License

MIT.
