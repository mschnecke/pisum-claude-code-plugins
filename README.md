# pisum-claude-code-plugins

The `pisum` marketplace of plugins for [Claude Code](https://claude.com/claude-code).

## Installation

Add the marketplace, then install a plugin from it:

```text
/plugin marketplace add mschnecke/pisum-claude-code-plugins
/plugin install pisum@pisum
```

## Plugins

| Plugin  | Version | Description                   |
| ------- | ------- | ----------------------------- |
| `pisum` | 5.0.0   | Pisum plugin for Claude Code. |

## Version history

### 4.0.0 — 2026-12-17

- `pisum` 5.0.0: The `openspec-to-tickets` skill now creates independent, blocking-linked issues instead of sub-tickets (GitLab Tasks, GitHub sub-issues). On GitLab, MRs into the feature branch no longer have "Resolve" in the title, so merging them does not close their tickets; close those by hand. The breakdown comment records each ticket's number, and breakdowns started with 4.1.0 can still be continued.

### 3.1.0 — 2026-12-01

- `pisum` 4.1.0: Added the `glab-create-issue` skill, invoked as `/pisum:glab-create-issue`, which creates a GitLab issue from the project's own issue template. Added the `openspec-to-tickets` skill, invoked as `/pisum:openspec-to-tickets`. It breaks a plan or issue into a main ticket and blocking-linked sub-tickets on GitLab or GitHub, with a branch, a draft MR/PR and, for each sub-ticket, an OpenSpec proposal.

### 3.0.0 — 2026-11-19

- `pisum` 4.0.0: The `opsx:explore-issue` command is now the `openspec-explore-issue` skill, invoked as `/pisum:openspec-explore-issue`. Removed the `code-review`, `git:clean_gone`, `git:commit-push-mr` and `opsx:explain-german` commands.

### 2.0.0 — 2026-11-18

- `pisum` 3.0.0: Renamed the plugin from `planning` to `pisum`. Commands are now invoked as `/pisum:<name>`; uninstall `planning@pisum` and install `pisum@pisum`.

### 1.1.0 — 2026-11-18

- `planning` 2.2.0: Added the `code-review`, `git:clean_gone` and `git:commit-push-mr` commands.

## Development

Each plugin is a top-level directory with its own `.claude-plugin/plugin.json`, listed in [.claude-plugin/marketplace.json](.claude-plugin/marketplace.json). Validate changes before committing:

```sh
claude plugin validate .
claude plugin validate ./pisum
```

To try a plugin without installing it, start Claude Code with `claude --plugin-dir ./pisum`.

Before a release, run the project skill `/update-bump` in Claude Code. It bumps the changed plugins' versions in `plugin.json` and `marketplace.json` and updates this README and `CLAUDE.md`. It does not commit.

## License

[MIT](LICENSE)
