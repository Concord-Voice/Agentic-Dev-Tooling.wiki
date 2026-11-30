Save your project settings in `.claude/repo-config.json` at its root. A full Claude project install adds an example and a field reference under `.claude/`. Start with one feature you use. Plain JSON makes the review straightforward when your project changes.

## Connect a test command

Suppose the project runs its test suite with `npm test` from the repository root. Use this configuration to declare the command.

~~~json
{
  "default_branch": "main",
  "quality_gate": {
    "enabled": true,
    "checks": [
      {"name": "project tests", "dir": ".", "group": "test", "cmd": "npm test"}
    ]
  }
}
~~~

Use your project’s actual branch, directory, and command. Review changes to commands like code. The quality-gate skill reads the trusted default branch’s configuration before executing checks. An unmerged change cannot redefine the check used to review itself. The client can request approval before running a configured command. [Quality gate](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/core-lifecycle/skills/verify-quality-gate/SKILL.md)

## Which keys affect which job?

| When your team needs to… | Configure | Decision to make |
| --- | --- | --- |
| Place issues on a project board | `project`, `board`, `labels` | Use the IDs, options, and labels that exist in your own repository and board. |
| Request the right review | `bots`, `review_agents` | Identify required reviewers, their GitHub identities, and which paths need specialist review. |
| Check docs after a code change | `docs_map.sources`, `docs_map.redundancy` | Map implementation paths to reader-facing docs and identify the owner of each repeated fact. |
| Review database changes | `migrations.dir` | Point it at the actual migration directory. |
| Check writes to sensitive code | `hooks.protected_patterns` | Supply regular expressions for the paths your team protects. An empty list selects no paths for this check. |
| Triage incoming feedback or dependency updates | `feedback_triage`, `weekly_deps` | Choose the destinations, disclosure policy, and dependency groups appropriate for the project. |

Run `jq empty .claude/repo-config.json` from the target checkout to validate JSON syntax. Review the field reference before adopting the sample’s project paths or IDs. [Field reference](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/config/repo-config.reference.md) · [Complete example](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/config/repo-config.example.json)

## What happens when a setting is missing?

`scripts/repo-config.sh` provides `rc_get` and `rc_has`. It resolves `$RC_FILE` when set. Otherwise it looks under `.claude/` at the Git root, or the working directory outside Git. For missing or null values, `rc_get` returns the requested fallback. It preserves explicit `false`, `0`, and empty strings.

Missing `jq` or malformed JSON can also produce the fallback.

The consumer decides what to do next. For example, a quality gate without configured checks can report Git state and identify the checks it could not verify. [Configuration reader](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/scripts/repo-config.sh) · [Troubleshooting](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Troubleshooting)

## Connect SonarQube

The optional Docker-based MCP template reads `SONARQUBE_TOKEN` and `SONARQUBE_ORG` from the client environment. Use a SonarCloud user token and your organization key. Set `SONARQUBE_URL` if you use a different endpoint. Keep credentials outside version control. Verify that the client can call the server after configuration. [MCP setup and token scope](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/config/mcp-README.md) · [Template](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/config/sonarqube.mcp.json)
