Refresh the target from a reviewed tooling revision. Run the same installer target and project path you originally selected. The ledger in the project tells the installer which copies it previously wrote.

```bash
./install.sh claude --project "../my-project"
git -C "../my-project" status --short
git -C "../my-project" diff
```

Review new untracked files alongside the diff. Commit the installed assets and their ledger together. Claude uses `.claude/.agentic-dev-tooling.lock`. Other targets use `.claude/.agentic-dev-tooling.<platform>.lock`. [Installer](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/install.sh)

## What does a refresh do to my work?

| State in your project | What to expect |
| --- | --- |
| File still matches the managed copy | The installer can update it when the source changes. |
| File differs from the managed copy | A normal refresh reports the local changes and skips the conflicting item. |
| Claude settings already have hooks | The full installer merges missing base hook entries and keeps existing entries. |
| Project reserves the item as an override | The installer skips the overlapping item, even with `--force`. |

If you intentionally maintain a local item, list its project-relative path in `.claude/agentic-protected-paths.json`. Use ordinary path components. A parent or child overlap also protects the item being copied. This file controls installer ownership. Runtime path checks use `hooks.protected_patterns` in a separate file. [Installer protection checks](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/install.sh) · [Runtime guardrails](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Guardrails)

```json
{
  "paths": [".claude/agents/code-reviewer.md"]
}
```

Before using `--force`, compare the local copy with the source and save any changes you want to keep. That switch can replace unprotected local edits.

## Distribute one shared set across projects

A project using the shared distribution model takes designated assets from a manifest. `scripts/sync-shared.sh` records their hashes in `.claude/.shared-tooling.lock.json`. A divergent local copy stops that sync before writes. Decide whether to keep an override or adopt the upstream version. `scripts/drift-check-shared.sh` reports a reserved item as `OVERLAY`. [Distribution model](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/docs/org-tooling-distribution.md) · [Shared manifest](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/config/shared-manifest.json) · [Drift check](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/scripts/drift-check-shared.sh)

For teams that want proposed Claude project updates, the supplied GitHub Actions template builds an installation patch. A separate job proposes the patch in a draft pull request. Follow the template’s setup steps and review the proposed changes. The template targets Claude project assets and the configuration helper. [Sync workflow template](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/templates/sync-tooling.yml)

Importing changes between product repositories uses a separate process. Its import list, private path exclusions, and last-imported commit decide which changes enter the downstream tree. Conflicting changes require a maintainer’s review. [Upstream import guide](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/docs/upstream-import.md)
