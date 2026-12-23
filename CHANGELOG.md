# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- Confirmation prompts now ask for an `approve` / `decline` choice instead of a required
  checkbox. Clients that show approvals as buttons, such as T3 Code, could not fill in the
  checkbox and cancelled every overwrite, delete, stop and restart without showing a prompt.
- The refusal for an unanswered prompt no longer implies that the user dismissed it.
- Confirmation prompts stay open for the documented 120 seconds. The MCP SDK's own default
  was closing them after 60. Aborting the tool call now also withdraws its prompt.

### Security

- Each confirmation prompt carries a unique request ID, so a client's "always allow"
  option cannot approve a later operation whose preview reads the same.

## [0.1.0] - 2026-09-26

First public release.

### Added

- 20 MCP tools over the Pterodactyl Client API: servers and live resources, console
  (read and send), files (list, read, write, binary upload, rename, copy, delete), power,
  backups (list, create, delete, download URL), schedules, allocations and startup
  variables.
- Guard module applied to every mutating tool: read-only mode, allowed-servers list,
  delete and kill switches, protected paths with exceptions, mutation budget, bulk-delete
  cap and power cooldown.
- Human confirmation via MCP elicitation, with a single-use, argument-bound confirmation
  token fallback.
- Automatic backup before file writes, deletes and `kill`, aborting if the backup fails.
- Append-only JSONL audit log with secret redaction.
- In-memory mock panel and MCP Inspector smoke test.

[0.1.0]: https://github.com/N1jada/pterodactyl-mcp/releases/tag/v0.1.0
