# Claude Code submission

**NOT SUBMITTED — needs Aaron's review and agreement to Publisher Terms.**

[Submission form](https://claude.ai/directory/manage)

- Repository URL — https://github.com/openonion/claude-plugins
- Organization / publisher — OpenOnion
- Marketplace name — `openonion`
- License — MIT

## Plugins

- `connectonion` — Set up the ConnectOnion CLI, diagnose installation issues and read your own WeChat history on macOS.
- `rem` — Search a local notebook of people, projects and decisions with sources. REM collection and upkeep are experimental.
- `handoff` — Preview and share a coding session with another agent after redaction and approval, or inspect an incoming handoff. Experimental.

## Test from the parent of the checkout

```sh
claude plugin validate ./claude-plugins
claude plugin validate ./claude-plugins/plugins/connectonion
claude plugin validate ./claude-plugins/plugins/rem
claude plugin validate ./claude-plugins/plugins/handoff
co --version
co doctor
co rem status --help
co handoff send --help
```

Follow the README to install locally by substituting the checkout path for the GitHub source. Check that all three plugins appear in `claude plugin list`. Ask for a setup check, a REM lookup plan and a handoff preview plan. Keep collection and delivery disabled.
