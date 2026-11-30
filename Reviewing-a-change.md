A reviewer needs a specific change, the behavior it should preserve, and evidence they can inspect. For example, a new role check might change which team members can edit a record. Give the reviewer the affected path, the expected permission rule, and tests for both allowed and denied requests.

## Choose the work you need

| Question | Useful starting point |
| --- | --- |
| Does the code preserve the documented behavior? | Give the code reviewer the diff, the acceptance check, and a reference to an existing caller. |
| Did the change affect a manual or example? | Give the docs reviewer the affected reader task and the project’s source-to-doc map. |
| Does the migration work with existing records? | Ask the migration reviewer to inspect the schema change, its reverse operation, and the project’s rollout requirements. |
| Does the implementation enforce the intended access boundary? | Ask for a static defensive review of the changed code and benign tests of the allowed and denied cases. |
| Can the project carry the change with less code? | Ask the scope reviewer to identify unnecessary behavior against the original issue. |

The lifecycle and reviewer packs supply common roles. Project-specific templates need real paths and policy before use. Check which role the client actually loaded. [Core reviewer sources](https://github.com/Concord-Voice/Agentic-Dev-Tooling/tree/main/plugins/core-lifecycle/agents) · [Migration reviewer](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/reviewer-packs/agents/migration-reviewer.md) · [Platform support](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Platform-support)

## Review a sensitive change twice

The repository calls this process *Recursive Criticism and Improvement*. Review the generated change, correct the findings, and repeat for complex security code. The procedure covers authentication, encryption, sensitive migrations, and Electron IPC. Have the author record what they checked. Run the relevant tests and static analysis on the actual revision. [Review procedure](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/docs/ai-workflows/rci-workflow.md) · [Prompt templates by code surface](https://github.com/Concord-Voice/Agentic-Dev-Tooling/tree/main/docs/ai-workflows/prompt-templates)

The project also includes reusable Copilot prompt examples for test writing, query analysis, encryption explanations, and code review. Adapt their language and assumptions to the consuming repository. A prompt example is a file you can read. It does not establish that an installed client can dispatch a specialist. [Copilot prompt examples](https://github.com/Concord-Voice/Agentic-Dev-Tooling/tree/main/docs/copilot-prompts) · [Code review profile and permissions](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/CAPABILITIES.md)

## Hand a finding back to the author

Name the file, describe the observed behavior, and explain how it affects the acceptance check. Include the commit you reviewed. If an external check has not returned, record its status separately. After the author changes the code, inspect the new commit and rerun the affected checks. A review estimate about a model cannot establish the result for a particular patch. [Enhanced review workflow](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/core-lifecycle/skills/enhanced-pr-review/SKILL.md) · [Model estimate limitations](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/docs/ai-workflows/model-security-baselines.md)
