One change can need three different descriptions. A reviewer needs to know what changed in the source. An operator needs to know which step changed. A person installing the update needs to know what they can now do.

## Update a technical guide

Start with the reader’s task. Check the implementation, its supported inputs, and any failure the reader might encounter. A contributor who changes a command flag can search the documentation for its old spelling. The reviewer can then verify the new example against the same code revision.

Use `ste-writing` for procedures, configuration, and technical reference. Give actions an actor. Keep option names, paths, and error messages exact. From the tooling checkout, run the bundled linter on the page you changed.

```bash
python3 plugins/writing/skills/ste-writing/ste-lint.py "../my-project/docs/setup.md"
```

Read each finding in context. A table, identifier, or quoted message can trigger a style check. Human review still needs to verify the command and decide whether the reader has enough context. For action-first output, `i-have-adhd` gives the reader an immediate next step. [Technical writing skill](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/writing/skills/ste-writing/SKILL.md) · [Action-first writing](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/writing/skills/i-have-adhd/SKILL.md)

## Build release notes from what shipped

Select the previous tag and the release target. Read the commits and merged contributions across that range. A release-cut PR can contain only the version bump while the range contains weeks of changes.

| Output | What a reader should find |
| --- | --- |
| Draft release body | The commit-derived record for the selected range, with issues or PRs where available. |
| Changelog details, when the project maintains one | One entry per outcome, with enough detail to trace the work and understand the change. |
| Version preamble | A short summary of the changes a person using the product will notice. |

Check configuration and migration changes for operator steps. Use `docs_map` to identify guides that may need updates. Check the release checklist against the project’s evidence before publishing a release. Drafting notes does not publish the artifact or verify an installation. [Release notes](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/release-ops/skills/release-notes/SKILL.md) · [Release checklist](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/release-ops/skills/release-checklist/SKILL.md)

## Triage routine work

`weekly-deps` groups incoming updates, inspects the actual diff, and checks CI and review. A development-only update and a production runtime change can require different review. The skill’s risk policy records the evidence behind the classification. Check the repository’s merge requirements separately.

`feedback-triage` groups feedback and uses the configured repositories and disclosure policy to route findings. Confirm the intended audience before publishing a report. `phase-status` reports current progress when several issues belong to the same release. [Dependency risk policy](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/release-ops/skills/weekly-deps/references/risk-policy.md) · [Feedback triage](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/release-ops/skills/feedback-triage/SKILL.md) · [Phase status](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/release-ops/skills/phase-status/SKILL.md)
