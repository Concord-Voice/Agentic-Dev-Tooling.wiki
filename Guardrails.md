A guardrail works when the client registers its event, matches the tool, and runs the script. A script sitting in `.claude/hooks/` proves only that the installer copied it.

## When checks run

| Event | Work done by the Claude base hooks |
| --- | --- |
| Before a tool call | Checks selected shell commands, reads or writes involving environment files, configured sensitive paths, and edits to applied migrations. |
| After an edit or write | Can format supported files and surface a test reminder. |
| When the user submits a prompt | Checks for recognizable credential patterns and can suggest the issue-creation workflow. |

The Claude project installer merges the base wiring into the target’s `.claude/settings.json`. The marketplace plugin registers its own hook manifest through Claude. The client’s event support changes the result after conversion. Copilot keeps prompt submission. Antigravity keeps pre-tool and post-tool checks. Check both the client and the tool you actually use. [Base settings](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/config/base.settings.json) · [Plugin hook registrations](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/plugins/guardrails/hooks/hooks.json) · [Platform support](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Platform-support)

## Configure a path your team owns

`hooks.protected_patterns` controls which paths the sensitive-path hook checks. For example, this fragment selects a project directory named `access-policy`. Place the field inside your project’s existing configuration.

~~~json
{
  "hooks": {
    "protected_patterns": ["(^|/)access-policy/"]
  }
}
~~~

Use a disposable checkout to test that configuration. Create a harmless sample under `access-policy/`, start a trusted client session, and request an edit. Check whether the client runs the registered hook and displays the block. Repeat with an ordinary file outside that directory. Record the client, hook event, and result before relying on the rule. [Hook configuration](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/config/repo-config.reference.md) · [Hook tests](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/scripts/test-hooks.sh)

## Where do repository rules still apply?

Repository permissions, protected branches, required tests, and code review operate independently of local assistant hooks. Keep those controls in place for changes made through a different client or directly through Git. A credential detector recognizes particular patterns. Keep actual credentials in your project’s approved secret store. [Threat model](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/docs/threat-model.md) · [Troubleshooting](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Troubleshooting)
