# AgentSkillsLab

Reusable, vendor-neutral skills for AI coding agents, built around evidence, reproducibility, and human review.

**Status:** early preview. The first skill is available; more workflows and compatibility testing are planned.

## Available skills

| Skill | Purpose |
| --- | --- |
| [change-verifier](skills/change-verifier/SKILL.md) | Check requirements, tests, regression risks, and evidence before declaring a code change complete. |

## Get started

Clone the repository:

```bash
git clone https://github.com/btapson/AgentSkillsLab.git
```

Open your own project in your coding agent. Give it the contents of the selected SKILL.md as instructions, or copy the skill to the location documented by your agent's skill loader. Review each skill before enabling it.

Try this prompt with the change-verifier skill:

> Verify my current code changes against the requested behavior. Run relevant tests if available and produce the evidence table. Do not edit files unless I ask you to fix an issue.

The skills are plain Markdown with metadata. They are intended for tools such as Claude Code and Codex, but native skill-loading behavior has not yet been tested across products or versions. No package installation is required to use the instructions manually.

## Design principles

- Prefer verifiable outcomes over claims of completion.
- Keep test commands and evidence visible.
- Keep private project data, credentials, and destructive actions out of default workflows.
- Require human review for consequential decisions.
- Favor small, composable skills with clear inputs and outputs.

## Contributing

Report problems or suggest a skill in [Issues](https://github.com/btapson/AgentSkillsLab/issues). For a pull request, include the intended use case, a reproducible example, limitations, and any verification performed. Do not include secrets or private data.

## Roadmap

- Task decomposition and handoff workflows
- Regression-test planning
- Read-only code review and release checklists
- Examples and automated checks of skill metadata

## License

[MIT](LICENSE).
