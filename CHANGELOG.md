# Changelog

This project follows the basic format of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). For tagged releases, use the version from the Git tag. The tagged release is maintained by the release owner in this English `CHANGELOG.md`; daily user-perceivable changes are recorded in the Chinese `CHANGELOG-zh.md` in this repository. Both files contain user-perceivable facts only and ship in the npm package.

For new releases, use headings in the format `## [x.y.z] - YYYY-MM-DD`. When an entry can be linked unambiguously to a GitHub issue, append `(#xx)`. Historical entries keep their original heading format.

## [Unreleased]

## [0.5.4] - 2026-12-04

- The development and verification baseline is aligned with Pi 1.8.0; `peerDependencies` are declared as `"*"` per Pi's official convention, without restricting the host version.

## [0.5.3] - 2026-11-25

### Changed

- The `/reminders` command and `reminders` tool support Pi 1.6.0.

## [0.5.2] - 2026-07-19

### Fixed

- **Long reminders crashed rendering in narrow terminals**: `reminders` tool results now return a real `Text` component in both collapsed and expanded states (previously they returned a raw string that bypassed width constraints); very long reminder lines (such as list items containing a full URL) now wrap automatically in `Text` instead of exceeding the terminal width and triggering a pi-tui assertion crash.
- **Short IDs could not be used for update/complete/delete**: users were shown the short ID (the first segment of the full UUID, e.g. `EBFFC5B8`), but reminders were located by exact comparison with the full ID, so a short ID could never match; falling back to searching the title for that ID string also failed, so every operation with a short ID reported "not found". With prefix matching (`starts with`), both short and full IDs now locate reminders correctly.

## [0.5.1] - 2026-07-16

### Changed

- **Human-readable tool-result projection**: `reminders` shows an operation summary by default and the full text result when expanded; internal `details` are no longer displayed directly.

## [0.5.0] - 2026-07-10

### Added

- **`reminders(action=list)` list reading**: added `dueFrom` / `dueTo` (absolute inclusive range, `YYYY-MM-DD` or `YYYY-MM-DD HH:MM`) and a positive-integer `limit`; results are sorted by due date ascending with undated items last. The tool layer uses strict calendar validation to reject empty strings and invalid values such as `02-30` / `24:00`.
- **`reminders(action=delete)` single-confirmation batch deletion**: added `queries[]` for multiple targets, resolving each target and deduplicating by ID; one confirmation summary shows both items to be deleted and unresolved items; after confirmation, deletions are attempted in order with per-item success or failure reasons. A single `query` remains supported.

## [0.4.0] - 2026-07-10

### Changed

- **Reworked the `/reminders` slash command interaction**:
  - `/reminders` with no arguments now deterministically lists currently incomplete items in the "Upcoming Tasks" list at zero LLM cost
  - `/reminders <natural language>` now hands the text back to the current session's LLM for interpretation, which then calls the `reminders` tool with the appropriate `action`
- Removed the old hand-typed command scheme: the `/reminders_list`, `/reminders_add`, `/reminders_complete`, `/reminders_delete`, and `/reminders_update` aliases, and the manually parsed verbs in `/reminders add|list|complete|delete|update`
- Migrated `scripts/test-extension-rpc.py` to the new paths: no-argument waits for a real `select`, non-empty waits for the current Pi session's `agent_start`; model interpretation, batch/update, or model-service fluctuations are no longer the extension's regression responsibility

### Fixed

- The command handler no longer throws a `send_user_message` error directly when the agent is busy; the non-empty natural-language path uses the `followUp` queue while busy
- `runOsa()` errors now include `stderr` to make real AppleScript failures easier to diagnose
- Added a reproducible TypeScript typecheck entry point: `tsconfig.json` + `npx tsc --noEmit`; tool results also satisfy the official `details` contract

## [0.3.0] - 2026-07-08

### Added

- **Added `update` support**: edits a reminder's `title / due / body` (title/date/notes) fields, exposed through three entry points: the `/reminders update` main command, the `/reminders_update` alias, and the `reminders` tool's `update` action.
  - Command form: `/reminders update <id_or_query> --title / --due / --body` (at least one field must be specified)
  - Risk level matches `add / complete`: executes directly with no confirmation dialog (reminders are cheap and reversible; only `delete` keeps a single confirmation)
  - Dates must use the absolute format `YYYY-MM-DD` or `YYYY-MM-DD HH:MM`
- Extended the `scripts/test-extension-rpc.py` regression flow to `add → update(title/due/body) → list → complete → delete`

## [0.2.0] - 2026-07-06

### Breaking

- **Dropped the rem CLI dependency in favor of osascript (the AppleScript channel)**: on macOS 26/27, rem is silently rejected by TCC because it lacks an Apple Developer ID signature (the EventKit hardened-runtime gate), making it unusable. Data operations now go through `osascript` directing Reminders.app over the Apple Events channel, reusing the app's authorization identity to bypass the signing deadlock.
- **Confirmation is now tiered by risk** (previously every write prompted for confirmation, with double confirmation for deletion):
  - `add` / `complete`: execute directly with no confirmation dialog (reminders are cheap and reversible, and the conversation already expressed intent)
  - `delete`: double confirmation reduced to a single confirmation
  - `list`: no confirmation (unchanged)

### Removed

- Removed the dependency on the `rem` CLI (`brew install BRO3886/tap/rem-cli`); Quick start no longer requires installing rem
- Removed `runRem` / `runRemJson` and `confirmAdd` / `confirmAddMany` / `confirmDeleteTwice` / `summarizeAddDrafts`

### Fixed

- Fixed `access denied` for the reminders tool on macOS 26/27: the root cause was the rem binary lacking hardened runtime + Developer ID signing, so TCC rejected it silently without showing an authorization prompt

### Changed

- The result-verification step in `scripts/test-extension-rpc.py` also moved off rem and now uses osascript for independent verification (so regression tests run on machines where rem is unavailable)
- Added `doc/决策档案/0001-放弃rem改用osascript并按风险分级确认.md`, documenting the root causes, trade-offs, and technical details of this backend switch and confirmation tiering

## [0.1.0]

- Initial extension-only public release: the `/reminders` command family + `reminders` tool, operating on Apple Reminders via the rem CLI
