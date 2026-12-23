# OpenOnion plugins for Claude Code

These skills guide an agent through the local [ConnectOnion CLI](https://github.com/openonion/connectonion). Install only the plugins you need. They contain instructions and metadata and require a terminal on the machine that holds your data.

| Plugin | Skills | Try asking |
| --- | --- | --- |
| [ConnectOnion](plugins/connectonion/skills/) | `connectonion`, `co-wechat` | “Check my installation without making changes.” or “Find the delivery date in my WeChat chat with Lin.” |
| [REM](plugins/rem/skills/rem/SKILL.md) (experimental) | `rem` | “What did we decide about the launch? Cite my existing REM pages.” |
| [Handoff](plugins/handoff/skills/handoff/SKILL.md) (experimental) | `handoff` | “Preview this session for Alex and stop before sending.” |

## Install the plugins

In Claude Code, add the marketplace and run the install lines you want.

```text
/plugin marketplace add openonion/claude-plugins
/plugin install connectonion@openonion
/plugin install rem@openonion
/plugin install handoff@openonion
```

From a terminal, the equivalent commands are

```sh
claude plugin marketplace add openonion/claude-plugins
claude plugin install connectonion@openonion
claude plugin install rem@openonion
claude plugin install handoff@openonion
claude plugin list
```

## Check the local CLI

Use the same Python environment as the agent. The 1.9.8a26 preview declares Python 3.10+. Use Python 3.11+ for the current source tree.

```sh
pip install connectonion
co --version
co doctor
co commands
```

The last two commands diagnose the installation and list available commands. Check the installed version for experimental features. Installing a plugin alone starts no collection.

## Choose what to enable

- **Setup** — `co init` sets up the machine identity, links bundled skills into Claude Code and Codex, starts the background Host and builds the first REM notebook. It can read sessions and connected mailboxes, include future mailboxes and schedule upkeep without prompting. Use `co init --no-rem` to skip REM setup or `co init --no-rem --no-host` to skip both services. Use `co init ./` for the current project.
- **WeChat** — Read only your own WeChat for Mac history on macOS. Nothing is sent through WeChat. Missing local history or database access can leave gaps.
- **REM** — Inspect existing pages first. Collection requires consent. Pages stay local, but configured models may process source material.
- **Handoff** — A draft can include the full session and code. Remove secrets and approve the exact text and recipient before sending.

[Documentation](https://docs.connectonion.com) · [REM](https://rem.openonion.ai) · [Handoff](https://handoff.openonion.ai) · [MIT license](LICENSE)

Other editions · [Codex](https://github.com/openonion/codex-plugins) · [Grok Bot and Cursor](https://github.com/openonion/grok-bot-plugins)
