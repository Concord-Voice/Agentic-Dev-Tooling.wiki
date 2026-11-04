## Check prerequisites

```bash
git clone https://github.com/Concord-Voice/Agentic-Dev-Tooling.git
cd Agentic-Dev-Tooling
./install.sh doctor
```

`doctor` checks for git, jq, gh, and npx, and prints a summary of the main platform gaps.

## Install for your platform

Run one command per platform you use. Each one takes `--project <path>`, which defaults to the current directory.

| Platform | Command | Notes |
| --- | --- | --- |
| Claude Code | `./install.sh claude` | Native. Add `--user` for `~/.claude`, or `--with-fleet` for multi-session supervision. |
| OpenAI Codex | `./install.sh codex` | Compiled with rulesync into `AGENTS.md`, skills, hooks, and `config.toml`. |
| GitHub Copilot | `./install.sh copilot` | Only prompt-submit hooks survive. You fill in `.vscode/mcp.json` by hand. |
| Antigravity | `./install.sh antigravity` | One hook event and project permissions are dropped. |
| Gemini CLI | `./install.sh gemini` | Writes `GEMINI.md` only. Prefer Antigravity unless you use Gemini Enterprise Code Assist. |

Every install is safe to re-run. Files that already match stay as they are. Files you edited by hand are skipped unless you pass `--force`.

## Claude Code marketplace

You can also add this repository as a Claude Code plugin marketplace and install single packs:

```text
/plugin marketplace add Concord-Voice/Agentic-Dev-Tooling
```

The marketplace delivers skills, agents, and hooks. It does not deliver `scripts/repo-config.sh` or the path-scoped rules in `.claude/rules/`. If you go marketplace-only, run `./install.sh claude` as well.

## Third-party tools

`./install.sh imports` prints where to get the third-party plugins we use, such as superpowers and graphify. It never downloads or installs them for you.
