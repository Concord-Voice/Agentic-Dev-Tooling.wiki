Suppose your team installs the same reviewer in Claude Code and Codex. Both installations start with source under `plugins/`. Each client reads its own native profile format. Each also decides which tools the reviewer may use.

```mermaid
flowchart TD
    Source["Source packs, shared references, and rules"] --> Installer["install.sh"]
    Installer --> Stage["Temporary Claude project for conversion"]
    Stage --> Convert["rulesync for supported instructions, hooks, and permissions"]
    Source --> Profiles["Native specialist renderer"]
    Convert --> Project["Files in the consuming checkout"]
    Profiles --> Project
    Installer --> Project
    Project --> Host["Client discovers files and applies its permissions"]
```

## From the pack to your project

The full Claude installation copies the relevant assets directly and merges hook registrations with existing settings. The conversion path stages a temporary Claude project. Its pinned rulesync version, 16.7.0, produces supported instructions, hook wiring, and permission output. Gemini receives the staged root instruction document directly. The native profile renderer handles specialists separately. [Installer](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/install.sh) · [Native renderer](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/scripts/render-agent-profiles.py)

Codex and Antigravity receive complete skill directories. Shared role tables and supporting scripts can matter as much as the entry file. Converted instructions can also inline rules that Claude applies only to matching paths. Review instructions in the context of the client that will consume them. [Platform capabilities](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/CAPABILITIES.md)

## From a request to a result

A user chooses a skill or assigns a task to a role. The skill supplies the procedure. A configured role supplies role instructions and a host-supported tool set. A hook can run when its registered event matches. Project configuration supplies paths, check commands, or routing details a particular step needs.

A read-only reviewer can identify a change and cite evidence. The contributor responsible for the code can apply a fix and run its test. A missing role, unavailable tool, or absent required review remains visible in the handoff. [Working an issue](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Working-an-issue) · [Configuration](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Configuration)

## What travels with the checkout?

Commit the adopted project assets and their installation ledger together. Include the helper files those assets reference. An absolute symlink into a developer’s machine has no target in a fresh cloud checkout. A relative link still needs its target to exist. MCP services, credentials, and account entitlements require separate provisioning. [Install and update behavior](https://github.com/Concord-Voice/Agentic-Dev-Tooling/blob/main/CAPABILITIES.md) · [Maintain an installation](https://github.com/Concord-Voice/Agentic-Dev-Tooling/wiki/Maintaining-an-installation)
