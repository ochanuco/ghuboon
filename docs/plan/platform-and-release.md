# Platform, Settings, and Release

OS integration, settings, error UX, testing, and packaging. See [PLAN.md](../../PLAN.md) for the MVP summary and the guardrails.

---

## Phase 11: OS Notifications

### Goal

Show OS notifications for high-priority new notifications.

### Tasks

- Define `IDesktopNotificationService`.
- Implement macOS notification support.
- Notify only for:
  - `review_requested`
  - `mention`
  - `team_mention`
  - `assign`
- Deduplicate notifications using `last_notified_at`.
- Do not notify for existing unread items on startup.
- Clicking notification should open GitHub.com if feasible.
- If notification click handling is difficult, show notification only and defer click behavior.

### Acceptance Criteria

- New high-priority notifications after initial sync produce OS notifications.
- Lower-priority notifications do not produce OS notifications.
- Existing startup unread notifications do not produce OS notifications.
- Duplicate notifications are suppressed.
- Notification failures do not break sync.

---

## Phase 12: macOS Menu Bar Residency

### Goal

Allow the app to remain available from the macOS menu bar.

### Tasks

- Add macOS menu bar icon.
- Add menu items:
  - Show Ghuboon
  - Sync now
  - Unread count
  - Settings
  - Quit
- Keep sync running while window is hidden if appropriate.
- Ensure app can hide/show main window.
- Define close-window behavior:
  - close hides window rather than quitting, if menu bar mode is enabled.

### Acceptance Criteria

- App appears in macOS menu bar.
- User can show/hide main window from menu bar.
- User can trigger sync from menu bar.
- App can quit from menu bar.
- Main window close behavior is predictable.

---

## Phase 13: Settings UI

### Goal

Create a minimal settings screen.

### Tasks

- Account section:
  - PAT input
  - validate token
  - replace token
  - remove token
- Sync section:
  - show sync interval as 5 minutes
  - manual sync
- Notifications section:
  - enable/disable OS notifications
  - show high-priority reasons
- Cache section:
  - show cache retention as 30 days
  - clear local cache
- Security section:
  - explain credential storage
  - explain encrypted database
- About section:
  - version
  - repository link

### Acceptance Criteria

- User can configure PAT.
- Token validation gives useful feedback.
- Token is not displayed after save.
- User can clear cache.
- User can disable OS notifications.
- Settings do not expose secrets.

---

## Phase 14: Error Handling and Status UX

### Goal

Make failures understandable and non-destructive.

### Tasks

- Implement error categories:
  - AuthError
  - NetworkError
  - RateLimitError
  - ApiCompatibilityError
  - DatabaseError
  - UnknownError
- Show status bar messages:
  - Last sync
  - Sync failed
  - Token invalid
  - Rate limit remaining
  - Offline or network failure
- Add retry affordance.
- Add clear action for invalid token.
- Ensure cached data remains visible during failures.

### Acceptance Criteria

- Invalid token shows a clear message.
- Network failure does not clear timeline.
- Rate limit state is visible.
- Database errors are logged and surfaced safely.
- No error display exposes PAT or raw Authorization headers.

---

## Phase 15: Testing

### Goal

Add meaningful tests around core behavior.

### Tasks

- Unit tests:
  - reason mapping
  - filtering
  - search
  - read-state transitions
  - redaction
  - cache pruning
- Integration tests:
  - SQLite migrations
  - encrypted database open
  - repository CRUD
- HTTP tests:
  - mock GitHub API responses
  - ETag 304 handling
  - 401/403/5xx handling
- UI smoke tests if practical.

### Acceptance Criteria

- Tests cover critical domain and infrastructure behavior.
- Tests do not require real PATs.
- Test fixtures contain synthetic or redacted data.
- CI can run tests without secrets.

---

## Phase 16: Packaging Investigation

### Goal

Investigate distribution path.

### Tasks

- Investigate macOS app bundle.
- Investigate `.dmg` creation.
- Investigate Windows installer options.
- Investigate code signing and notarization requirements.
- Investigate future auto-update options.
- Document findings in [`docs/packaging.md`](../packaging.md).

### Acceptance Criteria

- Packaging options are documented.
- MVP can still be run locally without installer.
- No premature auto-update implementation is added.
