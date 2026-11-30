The repository contains seven packs. Pick the job first, then check what your client can load. A template with unfinished placeholders needs project-specific work before a teammate can use it. [Platform support](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Platform-support)

| Pack | When to use it | What to expect |
| --- | --- | --- |
| [core-lifecycle](https://github.com/Concord-Voice/Agentic-Dev-Tooling/tree/main/plugins/core-lifecycle) | An issue needs investigation, implementation, and review. | Issue preparation, lifecycle coordination, CI checks, review guidance, and specialist profiles. |
| [guardrails](https://github.com/Concord-Voice/Agentic-Dev-Tooling/tree/main/plugins/guardrails) | Your client should check a tool call or remind the author about tests. | Event registrations and scripts for command checks, environment files, configured paths, migrations, and post-edit feedback. |
| [release-ops](https://github.com/Concord-Voice/Agentic-Dev-Tooling/tree/main/plugins/release-ops) | A maintainer has dependency updates, feedback, or a release to prepare. | Weekly dependency triage, phase status, feedback triage, release notes, and a release checklist. |
| [reviewer-packs](https://github.com/Concord-Voice/Agentic-Dev-Tooling/tree/main/plugins/reviewer-packs) | A reviewer needs context about a specific code surface. | Review methods and templates. Complete templates with the project’s actual rules and paths. |
| [fleet](https://github.com/Concord-Voice/Agentic-Dev-Tooling/tree/main/plugins/fleet) | A Claude desktop user supervises several sessions. | Optional session supervision. The desktop session-management MCP supplies the runtime operations. |
| [writing](https://github.com/Concord-Voice/Agentic-Dev-Tooling/tree/main/plugins/writing) | An author needs technical prose or structured output. | `ste-writing`, `i-have-adhd`, IPC channel audit, and migration authoring material. All four ship as skills. |
| [starter-memory](https://github.com/Concord-Voice/Agentic-Dev-Tooling/tree/main/plugins/starter-memory) | A team wants a few reusable lessons for its own project memory. | A collection to read and adopt selectively. Your client does not load it automatically. |

## Bundled, optional, or yours to finish?

The installer can copy a complete skill directory with its reference files. A `SKILL.md.template` is an authoring starting point. Fill it in for your stack and review it as project-owned content. A third-party entry in the imports registry points you to another project. Run `./install.sh imports` to see how to obtain it. [Marketplace catalog](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/.claude-plugin/marketplace.json) · [Attributions](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/ATTRIBUTIONS.md)

For a complete worked example, see [Working an issue](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Working-an-issue) or [Writing and release workflows](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Writing-and-release-workflows).
