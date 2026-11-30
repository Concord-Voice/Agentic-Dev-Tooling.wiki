Put a shared improvement in the pack that owns it. Keep project-specific paths, permission choices, and release policies with the project that uses them. This lets a second team adopt the change without inheriting your deployment assumptions.

## Choose an owner

| Change | Edit here | Check the result |
| --- | --- | --- |
| Skill instructions, scripts, or shared references | The owning `plugins/<pack>/skills/` directory | Install the pack in a disposable project. Open the skill’s referenced files there. |
| Specialist behavior or generated native profiles | The source agent instructions and the native profile renderer, as appropriate | Inspect the rendered profile for each affected client. |
| Event registrations or hook scripts | `plugins/guardrails/hooks/` and the corresponding base settings for a full install | Check both registration routes and exercise a harmless fixture. |
| Project-specific reviewer example | `plugins/reviewer-packs/templates/` | Complete a local copy and verify that its paths exist. |
| An external work or vendored skill | `imports/attributions.json` and the relevant pack files | Check its license, source pin, modification notes, and generated credit. |

A specialist template is a one-time starting point. Copy it to the consuming project’s agent directory, drop `.template` from its filename, and complete every `FILL:` slot. For example, a deployment configuration reviewer needs the real files that write and consume each setting. Inspect `git diff` before you share that profile. [Reviewer templates](https://github.com/Concord-Voice/Agentic-Dev-Tooling/tree/main/plugins/reviewer-packs/templates) · [Distribution guide](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/docs/org-tooling-distribution.md)

## Add a skill other workflows can call

Give the skill an entry file and keep its references beside it. Check whether a human or another skill will invoke it. A user-only skill cannot satisfy a required automatic dispatch. For a shared set of reviewers, the caller can dispatch the documented roles directly. Check the target client’s discovery rules and its available specialists. [Skill authoring rules](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/docs/rules/skill-authoring.md) · [Capability matrix](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/CAPABILITIES.md)

## Run the relevant checks

Run these from the tooling checkout. Select the test that covers your change.

```bash
bash scripts/test-repo-config.sh
bash scripts/test-install.sh
bash scripts/test-native-agents.sh
bash scripts/test-attributions.sh
bash scripts/publish-guard.sh
```

The platform smoke suite covers generated files for multiple clients. It uses `npx` to fetch pinned rulesync and needs network access. A passing file-level check still leaves host activation to verify in a fresh session. [CI tests](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/.github/workflows/ci.yml) · [Platform smoke suite](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/scripts/test-install-platforms.sh)

When you change the attribution manifest, regenerate the readable index and inspect the diff.

```bash
bash scripts/generate-attributions.sh > ATTRIBUTIONS.md
bash scripts/test-attributions.sh
```

The publish guard checks the tree against its public denylist. A maintainer’s CI can add private patterns. Review prose, sample IDs, paths, and screenshots for their intended audience before publication. [Import policy](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/imports/README.md) · [Public guard](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/scripts/publish-guard.sh)
