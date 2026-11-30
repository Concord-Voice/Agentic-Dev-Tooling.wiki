Suppose a command reads the wrong configuration when you run it from a subdirectory. The report names the symptom. Your first useful result is a repeatable case with a clear expected outcome.

## Establish the work

1. Record the command, working directory, expected configuration, and actual result. Use a disposable project with sample data.
2. Use `issue-brief` to understand the request and its dependencies. Use `issue-creation` when you need a new tracked issue.
3. State an acceptance check. For example, the same read should select the project’s configuration from its root and a nested directory.
4. Give the lifecycle workflow the issue and the repository context. Choose a mode that matches the work and your authority.

The lifecycle reads existing branch, issue, and pull request state when it resumes. Its stages cover investigation, design, implementation, validation, review, and follow-up. Planning and authoring checkpoints give the maintainer a chance to correct scope before a change reaches readers. [Issue brief](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/core-lifecycle/skills/issue-brief/SKILL.md) · [Lifecycle workflow](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/core-lifecycle/skills/dev-lifecycle/SKILL.md)

## Get a change ready for review

Collect a failing example, then ask the implementer for the smallest correction that satisfies the acceptance check. Run the same example against the change. Record its result and the relevant regression test.

A reviewer reads the affected source and tests. A documentation reviewer can follow the changed behavior into the manual. `verify-quality-gate` runs the project’s configured checks. `ci-status` reads CI results. Use the exact PR commit when assessing required checks and review. A green result on an older commit answers a different question.

[Reviewing a change](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Reviewing-a-change) · [Reproduce and fix](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/core-lifecycle/skills/reproduce-then-fix/SKILL.md) · [Quality gate](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/core-lifecycle/skills/verify-quality-gate/SKILL.md) · [CI status](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/core-lifecycle/skills/ci-status/SKILL.md)

## Resume after a review or failed check

Keep the issue, branch, PR, last reviewed commit, and outstanding result together. When a change addresses review feedback, run the relevant checks again. Confirm the reviewer’s disposition for the current commit. If a required role or service is unavailable, identify that dependency in the handoff. A code change, a review, a merge, and a successful deployment each have their own evidence. [Enhanced PR review](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/core-lifecycle/skills/enhanced-pr-review/SKILL.md)

## Which workflow is authoritative?

An ordinary project install supplies its own skills. An enrolled fleet host can resolve a verified edition from an owner-controlled cache. Use the verified skill path it returns. Resolve nested workflows and shared references from that same edition. Confirm that the host loaded each required native role. This edition mechanism serves a different purpose from Claude desktop session supervision. [Pinned workflow and role verification](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/CAPABILITIES.md) · [Resolver](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/scripts/resolve-fleet-workflow.py)
