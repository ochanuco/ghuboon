# Timeline Behavior

How the timeline, read state, sync, and OS notifications behave. See [ADR.md](../../ADR.md) for the index and the status legend.

---

## ADR-004: Use a Tween-like ALL Timeline as the Primary UI

**Status:** Accepted

### Context

The intended use is to skim notifications, not deeply read or process them inside the app. The user expects roughly 20 repositories and a notification velocity much lower than Twitter.

### Decision

Use a **Tween-like ALL timeline** as the primary view.

MVP tabs:

- All
- Review
- Mention
- My PRs
- Watching

### Consequences

- The application prioritizes flow and skim-read behavior.
- Repository tabs are not used as the primary navigation model.
- Repo filtering is still provided for narrowing the ALL timeline.
- Multi-column views are deferred as a future enhancement.

---

## ADR-005: Delegate Detailed PR/Issue Viewing to GitHub.com

**Status:** Accepted

### Context

Implementing full PR/Issue viewing, review submission, diff browsing, comments, and CI log inspection would significantly expand scope.

### Decision

Ghuboon opens relevant PRs/issues on **GitHub.com** for detailed work.

The app provides:

- Timeline overview
- Reason badges
- Repository and title information
- Basic expansion
- Open in GitHub
- Mark as read
- Copy URL

### Consequences

- The MVP remains focused.
- `repo` scope can be avoided for most cases.
- Some rich metadata such as labels, checks, and CI status may be unavailable in MVP.
- The product remains a notification client, not a GitHub Desktop replacement.

---

## ADR-014: Mark Notification as Read When Timeline Item Receives Focus/Selection

**Status:** Accepted

### Context

The desired behavior is that reading from the timeline should mark an item as read. The app is a skim-reading client, so explicit open is not required for read state.

### Decision

When a notification item receives focus or is selected in the timeline, mark it as read.

Also mark as read when:

- Opened in GitHub
- Explicitly marked as read

### Consequences

- Keyboard-driven reading becomes fast.
- Accidental selection may mark items as read.
- The UI should make the current focused item obvious.
- The read operation should be synced to GitHub.

---

## ADR-019: Include Repo Filter and Search in MVP

**Status:** Accepted

### Context

The app will handle around 20 repositories. ALL timeline is primary, but repo filtering and search help locate notifications quickly.

### Decision

Include both:

- Repo filter
- Search

in MVP.

### Consequences

- Timeline data needs efficient filtering.
- Search scope should initially cover repository full name, title, reason, and subject type.
- Full-text indexing can be deferred unless simple filtering is insufficient.

---

## ADR-020: Use 5-Minute Sync Interval

**Status:** Accepted

### Context

GitHub notifications are not expected to move as fast as social timelines. Polling too frequently wastes API quota and battery.

### Decision

Use a **5-minute automatic sync interval**.

Also support:

- Sync on startup
- Manual sync

### Consequences

- API usage remains moderate.
- Notifications are near-real-time enough for the intended use.
- ETag support should be implemented to reduce unnecessary payloads.
- Startup existing unread notifications should not produce OS notifications.

---

## ADR-021: Use OS Notifications for High-Priority Reasons Only

**Status:** Accepted

### Context

The app should not be noisy during work. OS notifications should be limited to high-signal events.

### Decision

Use OS notification functionality for:

- `review_requested`
- `mention`
- `team_mention`
- `assign`

Do not notify on startup for already-existing unread items.

### Consequences

- Important notifications can surface without overwhelming the user.
- Lower-priority notifications still appear in the timeline.
- Platform-specific notification implementation is required.
- Notification deduplication is required.

---

## ADR-022: Cache Notifications for 30 Days

**Status:** Accepted

### Context

Local cache is useful for startup display, offline use, filtering, and search. Long retention is unnecessary and increases local sensitive data.

### Decision

Cache notifications for **30 days**.

### Consequences

- Local data volume stays bounded.
- Private repository names and PR/Issue titles are retained for a limited period.
- A pruning job should run after sync or on startup.
- Raw JSON older than 30 days should be deleted.
