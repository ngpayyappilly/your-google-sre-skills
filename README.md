# your-google-sre-skills

Marketplace repository for **SRE Playbooks**, a Claude plugin with 57 practical Site Reliability Engineering playbooks, templates, worked examples and learning paths. The playbooks are original text informed by Google's public SRE books; this is an independent project, not affiliated with or endorsed by Google.

## Install (Claude Code)

```text
/plugin install sre-playbooks --marketplace ngpayyappilly/your-google-sre-skills
```

or in two steps:

```text
/plugin marketplace add ngpayyappilly/your-google-sre-skills
/plugin install sre-playbooks@ngpayyappilly-sre
```

## Where things are

- Plugin: [`plugins/sre-playbooks/`](plugins/sre-playbooks/) (manifest, skill, playbooks, templates, evals). Read its README for details and for the claude.ai upload steps.
- Marketplace manifest: `.claude-plugin/marketplace.json`.

Directory submission: set the plugin path to `plugins/sre-playbooks`.

License: MIT.
