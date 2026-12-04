# Foundation

Project skeleton, domain model, credentials, logging, and encrypted storage. See [PLAN.md](../../PLAN.md) for the MVP summary and the guardrails.

---

## Phase 0: Repository and Project Skeleton

### Goal

Create the initial repository structure and baseline .NET solution.

### Tasks

- Create public repository.
- Create `.gitignore`.
- Create `README.md`.
- Add `ADR.md` and `PLAN.md`.
- Create .NET solution.
- Create main Avalonia application project.
- Create test project.
- Add basic directory structure:
  - `src/Ghuboon.App`
  - `src/Ghuboon.Core`
  - `src/Ghuboon.Infrastructure`
  - `tests/Ghuboon.Tests`
- Add formatting/editor config.
- Add initial CI workflow for build and test if desired.

### Acceptance Criteria

- Repository builds locally.
- Avalonia app starts and displays a placeholder window.
- Tests run successfully.
- No secrets or real GitHub notification payloads are committed.

---

## Phase 1: Application Architecture and MVVM Shell

### Goal

Establish the basic application structure and UI shell.

### Tasks

- Add MVVM foundation.
- Create main application services:
  - `IAppSettingsService`
  - `INavigationService` if needed
  - `ITimelineService`
- Create main ViewModels:
  - `MainWindowViewModel`
  - `TimelineViewModel`
  - `TimelineItemViewModel`
  - `SettingsViewModel`
- Create placeholder views:
  - `MainWindow`
  - `TimelineView`
  - `SettingsView`
- Add top bar placeholder:
  - app name
  - sync button
  - unread count placeholder
  - search box placeholder
  - settings button
- Add tab row:
  - All
  - Review
  - Mention
  - My PRs
  - Watching
- Add timeline placeholder data.

### Acceptance Criteria

- App shows the main window with a placeholder timeline.
- Tabs can be selected.
- Search input is visible.
- The app has no GitHub API dependency yet.
- UI logic is represented in ViewModels rather than code-behind where practical.

---

## Phase 2: Domain Model

### Goal

Define the core domain entities and enums.

### Tasks

- Define `Account`.
- Define `RepositoryRef`.
- Define `GitHubNotification`.
- Define `NotificationSubject`.
- Define `NotificationReason`.
- Define `NotificationReadState`.
- Define `TimelineFilter`.
- Define `SyncState`.
- Define reason mapping:
  - `review_requested` -> Review
  - `mention` -> Mention
  - `team_mention` -> Mention or TeamMention
  - `assign` -> Assigned
  - `author` -> MyPr
  - `comment` -> Comment
  - `state_change` -> State
  - `subscribed` -> Watching
- Add unit tests for reason mapping.

### Acceptance Criteria

- Domain models do not depend on Avalonia, SQLite, or HttpClient.
- Reason mapping is tested.
- Unknown reasons are handled safely.

---

## Phase 3: Secure Credential Storage

### Goal

Store PAT and database encryption key using OS credential storage.

### Tasks

- Define `ICredentialStore`.
- Implement macOS credential storage using Keychain-compatible access.
- Add placeholder or interface for future Windows Credential Manager implementation.
- Store PAT under a stable account-specific key.
- Store DB encryption key under an app-specific key.
- Add credential redaction utilities.
- Add settings UI for entering a PAT.
- Validate that saved tokens cannot be displayed again after saving.
- Add token deletion/reset flow.

### Acceptance Criteria

- PAT is not stored in SQLite, config files, or logs.
- PAT can be saved and retrieved from OS credential storage on macOS.
- DB encryption key can be generated and retrieved.
- Logs do not show PAT values.
- Settings UI allows entering/replacing the PAT.

---

## Phase 4: Serilog and Secret Redaction

### Goal

Add structured logging safely.

### Tasks

- Add Serilog.
- Configure file logging to an app data directory.
- Define log retention.
- Implement redaction for:
  - Authorization headers
  - classic PAT-like values
  - fine-grained PAT-like values
  - credential material
- Ensure raw HTTP requests are not logged by default.
- Add error categories:
  - AuthError
  - NetworkError
  - RateLimitError
  - ApiCompatibilityError
  - DatabaseError
  - UnknownError

### Acceptance Criteria

- Logs are written locally.
- Logs contain useful sync and error information.
- Logs never include PATs or Authorization headers.
- Redaction unit tests cover representative token-like strings.

---

## Phase 5: Encrypted SQLite Storage

### Goal

Create the local encrypted database.

### Tasks

- Select SQLCipher-compatible SQLite package compatible with .NET 10, macOS, and future Windows.
- Initialize database with encryption key from credential store.
- Add Dapper.
- Add migration mechanism.
- Create tables:
  - `accounts`
  - `repositories`
  - `notifications`
  - `notification_local_states`
  - `sync_states`
  - `app_settings`
- Include `account_id` in account-scoped tables.
- Store `raw_json`.
- Store ETag and last sync state.
- Add cache pruning for data older than 30 days.

### Schema

The schema is defined by the migrations in [`Migrations.cs`](../../src/Ghuboon.Infrastructure/Storage/Migrations.cs).

### Acceptance Criteria

- Database is encrypted.
- Database opens with key from OS credential storage.
- Tables are created by migration.
- Dapper repositories can insert and query sample notification data.
- Cache pruning deletes records older than 30 days.
- Schema supports multiple accounts even though UI supports one account.
