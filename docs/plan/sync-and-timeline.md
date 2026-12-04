# Sync and Timeline

GitHub API access, the sync pipeline, and the timeline UI. See [PLAN.md](../../PLAN.md) for the MVP summary and the guardrails.

---

## Phase 6: GitHub API Client

### Goal

Implement the GitHub Notifications API client using HttpClient.

### Tasks

- Define `IGitHubApiClient`.
- Implement token-based API requests.
- Add user validation endpoint.
- Add notification listing.
- Add notification thread read operation.
- Add mark all/read operations only if needed.
- Add ETag support using `If-None-Match`.
- Capture response ETag.
- Capture rate limit headers.
- Handle HTTP statuses:
  - 200
  - 304
  - 401
  - 403
  - 404
  - 422
  - 5xx
- Add SAML SSO / organization authorization error messaging when detected.
- Convert API DTOs to domain models.
- Do not require `repo` scope.

### Acceptance Criteria

- PAT can be validated.
- Notifications can be fetched from GitHub.com.
- 304 responses do not overwrite existing cached data.
- Rate limit information is captured.
- Read operation marks a notification thread as read on GitHub.
- Authorization headers are never logged.

---

## Phase 7: Sync Pipeline

### Goal

Build the sync process that connects credentials, GitHub API, database, and UI.

### Tasks

- Define `INotificationSyncService`.
- On startup, load cached notifications first.
- On startup, perform sync.
- Add manual sync command.
- Add 5-minute periodic sync.
- Use ETag from `sync_states`.
- Upsert notifications.
- Preserve local state.
- Detect new notifications since last successful sync.
- Do not trigger OS notifications for already-existing unread items on startup.
- Prune cache older than 30 days after successful sync or startup.
- Update status bar:
  - last sync
  - unread count
  - rate limit remaining
  - sync error state

### Acceptance Criteria

- Cached timeline appears before network sync completes.
- Manual sync works.
- Automatic sync runs every 5 minutes.
- ETag is reused.
- Existing startup unread items do not produce OS notifications.
- Sync failures preserve cached data in the UI.
- Cache pruning works.

---

## Phase 8: Timeline UI

### Goal

Implement the main Tween-like timeline.

### Tasks

- Render notification rows as 2-line items.
- Show unread marker.
- Show reason badge.
- Show repository full name.
- Show subject title.
- Show relative updated time.
- Show second-line context from reason/subject data.
- Implement item expansion.
- Add action buttons on expansion:
  - Open GitHub
  - Mark as read
  - Copy URL
- Add keyboard navigation.
- Mark item as read when it receives focus or selection.
- Keep focused item visually obvious.
- Avoid marking read repeatedly if already read.

### Acceptance Criteria

- Timeline displays real cached notifications.
- Selecting/focusing an unread item marks it as read.
- Mark-as-read syncs to GitHub.
- Opening GitHub opens the correct browser URL.
- Copy URL copies the correct URL.
- Expanded row shows actions.
- Basic keyboard navigation works.

---

## Phase 9: Tabs, Repo Filter, and Search

### Goal

Add timeline filtering behavior.

### Tasks

- Implement tabs:
  - All
  - Review
  - Mention
  - My PRs
  - Watching
- Implement repo filter dropdown.
- Implement search box.
- Search fields:
  - repository full name
  - title
  - reason
  - subject type
- Ensure filters combine predictably:
  - selected tab
  - selected repo
  - search text
- Add empty-state messages.

### Acceptance Criteria

- Tabs filter the timeline.
- Repo filter narrows the selected tab.
- Search narrows the current result set.
- Clearing filters returns to expected ALL view.
- Filtering is fast enough for expected local cache size.

---

## Phase 10: Read State Behavior

### Goal

Finalize read-state semantics.

### Tasks

- On focus/selection:
  - update local focused timestamp
  - mark notification read through GitHub API
  - update local unread state
- On Open in GitHub:
  - open browser
  - mark read if not already read
- On Mark as read:
  - mark read without opening browser
- Add retry behavior for failed read sync.
- Make read operation idempotent.
- Avoid blocking UI during read sync.
- Surface failures unobtrusively.

### Acceptance Criteria

- Focused unread item becomes read.
- Opened item becomes read.
- Explicit mark read works.
- UI remains responsive.
- Failed read operation does not crash the app.
- Subsequent sync reconciles with GitHub state.
