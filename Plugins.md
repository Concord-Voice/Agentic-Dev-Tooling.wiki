Seven packs. Install them one at a time from the marketplace, or together with `install.sh`.

* **core-lifecycle** - The `/dev-lifecycle` orchestrator that takes an issue to a merge-ready pull request, plus `/issue-creation`, `/pr-creation`, `/enhanced-pr-review`, `/ci-status`, and the general agent roster.
* **guardrails** - Safety hooks. They block destructive commands, protect secrets and sensitive paths, detect leaked keys, and protect applied database migrations.
* **release-ops** - `/release-notes`, `/release-checklist`, `/weekly-deps`, `/phase-status`, and `/feedback-triage`.
* **reviewer-packs** - Specialist reviewers, including the `red-team` method that builds a working exploit before it reports a finding. Fill-in templates cover RBAC, crypto, and deployment config for your own stack.
* **fleet** - Multi-session supervision for the Claude Code desktop app. It does nothing elsewhere. Opt in with `--with-fleet`.
* **writing** - `/ste-writing` for plain technical English, `/i-have-adhd` for action-first output, `/ipc-channel-audit`, and `/create-migration`.
* **starter-memory** - Optional seed facts about gh, git, CI, and subagent habits for your own project memory. It never loads on its own.

The full descriptions are in [.claude-plugin/marketplace.json](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/.claude-plugin/marketplace.json). Credit for everything we did not write is in [ATTRIBUTIONS.md](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/ATTRIBUTIONS.md).
