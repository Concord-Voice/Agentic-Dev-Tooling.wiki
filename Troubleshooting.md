Start in the checkout where the assistant ran. Record the client, tooling revision, installation mode, project path, and observed result. These details distinguish an installation problem from a missing runtime feature.

| What you see | What to check | Next action |
| --- | --- | --- |
| The installer reports success, but your app has no new skills | `pwd`, the explicit `--project` value, and the target’s expected output | Inspect the target checkout. Start a fresh session there. A Gemini install produces instructions only. |
| A specialist file exists, but the client cannot dispatch it | Native filename, client project trust, model entitlement, and allowed tools | Inspect the active host’s profile list. Supply missing role dependencies or report the role as unavailable. |
| Copilot has a reviewer, but no new skill library | The target you installed | The Copilot installer writes its custom reviewer and instructions. Use a skill-bearing target if your workflow needs those assets. |
| A command hook never fires | The event type, generated registration, matcher, and trust decision | Compare the client’s supported events. Verify expected behavior with a harmless fixture in a disposable project. |
| A local edit stays the same after refresh | The installer’s skip message and ownership ledger | Compare the local item with upstream. Keep a deliberate override in the protected-paths file. |
| A configured feature silently uses its default | JSON syntax, actual project root, key name, and `jq` availability | Run the checks below. Inspect the skill’s documented default and trusted branch. |
| A SonarQube check cannot query its server | Docker, client-visible environment variables, and MCP server status | Follow the MCP setup, then verify a read operation from that same client session. |

## Check the project configuration

Run these commands from the consumer checkout.

```bash
git rev-parse --show-toplevel
jq empty .claude/repo-config.json
jq '.quality_gate.checks[]? | {name, dir, group}' .claude/repo-config.json
```

An absent configuration is valid for many skills. If your workflow depends on a particular key, check whether it exists on the trusted default branch. `jq empty` validates syntax. It cannot confirm that a directory exists or that the project’s test command succeeds. [Configuration](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Configuration)

## My install worked locally but failed in CI

Inspect a clean checkout of the committed project tree. Check that a referenced script, `_shared/` directory, or symlink target is present there. Inspect paths containing spaces. A cloud job has its own credentials, filesystem, tools, and project trust. Compare the failed operation with the client’s documented support. [Capabilities](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/CAPABILITIES.md) · [Platform smoke suite](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/scripts/test-install-platforms.sh)

## Report a problem

Include the command, a sample project path, the expected output file, and the observed result. Supply the smallest example that shows the issue. Remove credentials and personal paths from the report. Use the security reporting policy for sensitive findings. [Repository issues](https://github.com/Concord-Voice/Agentic-Dev-Tooling/issues) · [Security policy](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/SECURITY.md)
