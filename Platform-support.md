Choose the client your team actually opens in the project. The same source pack can produce different files and different runtime behavior.

| Full project install | Instructions and skills | Specialists | Hooks and external tools |
| --- | --- | --- | --- |
| Claude Code | Path-scoped rules and `.claude/skills/` | Markdown in `.claude/agents/` | Merges base hooks into `.claude/settings.json`. Optional desktop fleet pack. |
| Codex | `AGENTS.md` and `.agents/skills/` | TOML in `.codex/agents/` | Emits `.codex/hooks.json` and project permission configuration. Configure connectors separately. |
| GitHub Copilot | `.github/copilot-instructions.md`. Other targets can supply discoverable skills. | `.github/agents/code-reviewer.agent.md` | Keeps the prompt-submit hook. Local MCP scaffold and cloud repository settings have separate scopes. |
| Antigravity | `AGENTS.md` and `.agents/skills/` | Code review, docs, tests, and feedback profiles in `.agents/agents/` | Keeps pre-tool and post-tool hooks. Prompt submission and project-level permission generation are unavailable here. |
| Gemini CLI | `GEMINI.md` | None from this installer | None from this installer. |

Claude’s pack roster and its `--agents-only` roster differ. The latter installs the portable specialist set. Codex gets native profiles for implementation, review, research, and other tasks. The Antigravity test writer returns a validation command for the caller to run. Copilot’s custom reviewer can analyze a PR and supplied CI evidence. GitHub controls its separate automatic PR review service. [Capability matrix and model policy](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/CAPABILITIES.md)

## Confirm the client loaded what you installed

1. Start a fresh session in the target repository. Confirm the client trusts the project.
2. Open its available profiles. Check the native name, model availability, and allowed tools for the work.
3. For a skill, verify the installed bundle contains its instructions and referenced helpers.
4. For a hook, check the generated event and matcher. Test with a harmless example in a disposable checkout.
5. For an MCP-dependent task, confirm the active session exposes the required operations. A configuration file alone cannot answer that question.

Client permissions, model access, and account settings can restrict an installed profile. A CLI session and a cloud reviewer can have different tools. Record the client you actually tested. [Native profile renderer](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/scripts/render-agent-profiles.py) · [Guardrails](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Guardrails) · [Troubleshooting](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Troubleshooting)
