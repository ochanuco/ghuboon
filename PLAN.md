# PLAN.md

# Ghuboon Implementation Plan

Ghuboon is a macOS-first desktop timeline client for GitHub notifications.

The plan is written for incremental implementation and is suitable for use with coding agents. Each phase includes goals, tasks, and acceptance criteria, and lives in a topic file under [`docs/plan/`](docs/plan/).

## MVP Summary

### Product Goal

Build a Tween-like ALL timeline client that lets the user skim GitHub notifications and open important items on GitHub.com.

### MVP Includes

- macOS-first Avalonia desktop app
- C# / .NET 10
- MVVM structure
- classic PAT authentication
- PAT storage in OS credential store
- encrypted SQLite cache using a SQLCipher-compatible approach
- Dapper-based data access
- HttpClient-based GitHub Notifications API client
- Serilog logging with secret redaction
- ALL timeline
- Tabs: All / Review / Mention / My PRs / Watching
- Repo filter
- Search
- 2-line notification rows with expansion
- Read-on-focus/selection behavior
- Open in GitHub
- Mark as read
- Copy URL
- 5-minute sync interval
- startup sync
- manual sync
- OS notifications for high-priority reasons
- macOS menu bar residency
- 30-day cache retention

### MVP Excludes

- GitHub Enterprise Server custom host support
- OAuth
- GitHub App authentication
- 1Password integration
- `repo` scope requirement
- CI Failed detection
- PR review posting
- Issue comment posting
- diff display
- GitHub Actions log display
- full GitHub.com replacement UI
- dark mode requirement
- multi-column UI
- Windows task tray support
- automatic update
- finalized installer/dmg distribution
- code signing/notarization

---

## Phases

| Phase | Topic file |
|-------|------------|
| [Phase 0: Repository and Project Skeleton](docs/plan/foundation.md#phase-0-repository-and-project-skeleton) | Foundation |
| [Phase 1: Application Architecture and MVVM Shell](docs/plan/foundation.md#phase-1-application-architecture-and-mvvm-shell) | Foundation |
| [Phase 2: Domain Model](docs/plan/foundation.md#phase-2-domain-model) | Foundation |
| [Phase 3: Secure Credential Storage](docs/plan/foundation.md#phase-3-secure-credential-storage) | Foundation |
| [Phase 4: Serilog and Secret Redaction](docs/plan/foundation.md#phase-4-serilog-and-secret-redaction) | Foundation |
| [Phase 5: Encrypted SQLite Storage](docs/plan/foundation.md#phase-5-encrypted-sqlite-storage) | Foundation |
| [Phase 6: GitHub API Client](docs/plan/sync-and-timeline.md#phase-6-github-api-client) | Sync and Timeline |
| [Phase 7: Sync Pipeline](docs/plan/sync-and-timeline.md#phase-7-sync-pipeline) | Sync and Timeline |
| [Phase 8: Timeline UI](docs/plan/sync-and-timeline.md#phase-8-timeline-ui) | Sync and Timeline |
| [Phase 9: Tabs, Repo Filter, and Search](docs/plan/sync-and-timeline.md#phase-9-tabs-repo-filter-and-search) | Sync and Timeline |
| [Phase 10: Read State Behavior](docs/plan/sync-and-timeline.md#phase-10-read-state-behavior) | Sync and Timeline |
| [Phase 11: OS Notifications](docs/plan/platform-and-release.md#phase-11-os-notifications) | Platform, Settings, and Release |
| [Phase 12: macOS Menu Bar Residency](docs/plan/platform-and-release.md#phase-12-macos-menu-bar-residency) | Platform, Settings, and Release |
| [Phase 13: Settings UI](docs/plan/platform-and-release.md#phase-13-settings-ui) | Platform, Settings, and Release |
| [Phase 14: Error Handling and Status UX](docs/plan/platform-and-release.md#phase-14-error-handling-and-status-ux) | Platform, Settings, and Release |
| [Phase 15: Testing](docs/plan/platform-and-release.md#phase-15-testing) | Platform, Settings, and Release |
| [Phase 16: Packaging Investigation](docs/plan/platform-and-release.md#phase-16-packaging-investigation) | Platform, Settings, and Release |

---

## Future Work

### Multi-account UI

- Add multiple account settings.
- Allow account switching or merged timeline.
- Show account badge on notification rows.

### Windows Support

- Implement Windows Credential Manager.
- Implement Windows task tray.
- Implement Windows notifications.
- Package Windows installer.

### GitHub Enterprise Server

- Add custom host URL.
- Add API base URL setting.
- Validate server API compatibility.
- Handle Enterprise Server notification API differences.

### Enhanced Metadata

- Optional `repo` scope mode.
- Fetch labels.
- Fetch PR/Issue state.
- Fetch review status.
- Fetch check status.
- Add CI Failed tab.

### Multi-column UI

- Add TweetDeck-like columns.
- Allow saved column filters.
- Persist column layout.

### Distribution

- macOS `.dmg`
- Windows installer
- Code signing
- Notarization
- Auto-update strategy

---

## Implementation Guardrails

- Do not store PAT in SQLite.
- Do not store PAT in config files.
- Do not log PAT.
- Do not commit real notification payloads.
- Do not require `repo` scope for MVP.
- Do not implement GitHub.com replacement features in MVP.
- Do not add CI Failed detection until enhanced metadata is explicitly planned.
- Do not implement OAuth/GitHub App/1Password in MVP.
- Keep the app focused on skim-reading notifications.
