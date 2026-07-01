# Email Marketing Premium Skill

A public Agent Skill for creating, auditing, and coding professional email marketing assets: premium campaigns, transactional emails, lifecycle flows, newsletters, HTML templates, inline CSS, responsive layouts, Outlook-safe markup, accessibility, deliverability, and QA checklists.

## Install

### As a Claude Code plugin (recommended)

This repository is both the plugin and its marketplace. Add the marketplace, then install the plugin:

```txt
/plugin marketplace add fabio-padilha/email-marketing
/plugin install email-marketing-premium@email-marketing-premium
```

After installing, run `/reload-plugins` (or restart) and the skill activates automatically when relevant. You can also invoke it directly:

```txt
/email-marketing-premium:email-marketing-premium
```

Plugin skills are namespaced as `/<plugin>:<skill>`. To update later, push changes to the repo and run `/plugin marketplace update email-marketing-premium`.

### Test locally without installing

Clone the repo and load it directly:

```txt
claude --plugin-dir ./email-marketing
```

### Standalone skill install (no plugin)

If you only want the skill, copy this folder into a skills directory instead.

Project-level:

```txt
.claude/skills/email-marketing-premium/
```

User-level:

```txt
~/.claude/skills/email-marketing-premium/
```

Then use it naturally or invoke it as `/email-marketing-premium`.

## Structure

```txt
email-marketing-premium/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── SKILL.md
├── skill.json
├── README.md
├── LICENSE
├── references/
│   ├── accessibility.md
│   ├── copywriting.md
│   ├── deliverability.md
│   ├── email-types.md
│   ├── platform-notes.md
│   ├── qa-checklist.md
│   └── responsive-html.md
├── assets/
│   ├── snippets/
│   │   ├── bulletproof-button.html
│   │   ├── hidden-preheader.html
│   │   └── outlook-conditionals.html
│   └── templates/
│       ├── plain-text-starter.txt
│       ├── responsive-email-starter.html
│       └── transactional-email-starter.html
└── evals/
    ├── acceptance-tests.md
    └── sample-briefs.md
```

## Public repository notes

- `SKILL.md` is the real skill manifest according to the Agent Skills format.
- `skill.json` is included as optional package metadata for GitHub discovery, catalogs, or future automation. It is not required by the core Agent Skills spec.
- The skill intentionally avoids executable scripts and privileged tool permissions.
- Review and adapt local legal/compliance notes before using in regulated industries or specific countries.

## Sources to monitor

Email rules and deliverability expectations change. Recheck these periodically:

- Gmail sender guidelines: https://support.google.com/mail/answer/81126
- Yahoo Sender Hub: https://senders.yahooinc.com/best-practices/
- Agent Skills specification: https://agentskills.io/specification
- Claude Code skills docs: https://code.claude.com/docs/en/skills

## License

MIT
