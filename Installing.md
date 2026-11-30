Run the installer from the tooling checkout. Give it the path to the project where your assistant will work. Without `--project`, the current directory is the target.

```bash
git clone https://github.com/Concord-Voice/Agentic-Dev-Tooling.git
cd Agentic-Dev-Tooling
./install.sh doctor
```

`doctor` checks for `git`, `jq`, `gh`, and `npx`. It prints the main differences between clients. A successful check tells you those tools are available. Check the resulting files and start a new session to confirm what the client can use. [Platform support](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Platform-support)

## Try a specialist first

Use this option when the project already has its own instructions, hooks, and skills. Replace `../my-project` with your checkout throughout this guide. Quote the path if it contains spaces.

```bash
./install.sh codex --agents-only --project "../my-project"
ls -1 "../my-project/.codex/agents/"
```

This mode installs the selected client’s profiles and records their hashes. It works offline with Bash, `jq`, and Python 3. It supports Claude Code, Codex, Copilot, and Antigravity. Provision any skills or rules your chosen role requires. Start the client in the target checkout and confirm that it lists the role you intend to use. [Native profiles and dispatch](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/CAPABILITIES.md)

## Install project instructions, skills, and hooks

Run one command per client your project uses. The table of platform capabilities describes the output for each target.

```bash
./install.sh claude --project "../my-project"
./install.sh codex --project "../my-project"
./install.sh copilot --project "../my-project"
./install.sh antigravity --project "../my-project"
./install.sh gemini --project "../my-project"
```

Review the changes in the target repository. Include the installer’s lock file with the assets you adopt. On Claude, check `.claude/settings.json` for the merged hook registrations. Gemini receives a `GEMINI.md` instruction file. For other clients, compare generated instructions and hooks with the client’s supported events. [Installer](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/install.sh) · [Platform support](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Platform-support)

## Choose the installation scope

- Use `./install.sh claude --user` to install for your Claude user account. A project install gives teammates files they can review in Git.
- Add `--with-fleet` to a full Claude installation if you use desktop session supervision. The active desktop session also needs the session-management MCP.
- For individual Claude packs, enter `/plugin marketplace add Concord-Voice/Agentic-Dev-Tooling` in Claude Code. Choose a pack through its plugin interface. Use a full project install if you need path-scoped rules or the `scripts/repo-config.sh` helper.
- Run `./install.sh imports` to print upstream installation instructions for optional third-party tools. Choose and install each dependency separately.

See [pack contents](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Plugins), [project settings](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Configuration), and [installer updates](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Maintaining-an-installation).
