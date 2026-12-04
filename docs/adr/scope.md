# Platform and MVP Scope

What the MVP supports, defers, or excludes. See [ADR.md](../../ADR.md) for the index and the status legend.

---

## ADR-013: Design Database for Multiple Accounts While MVP UI Supports One Account

**Status:** Accepted

### Context

Multiple accounts are desirable, but implementing full multi-account UI in MVP adds complexity.

### Decision

Design the schema with account support from the beginning.

MVP UI supports a single configured account.

### Consequences

- Tables include `account_id`.
- Future multi-account UI can be added without major schema rewrites.
- MVP avoids account switching and aggregation complexity.
- Sync logic can be written with account boundaries in mind.

---

## ADR-015: Use macOS Menu Bar Residency for MVP

**Status:** Accepted

### Context

The app is intended to be used during work and should remain available without occupying constant window focus.

### Decision

Implement **macOS menu bar residency** in MVP.

Windows task tray support is deferred.

### Consequences

- macOS-first usage is supported.
- Platform-specific menu bar behavior must be implemented.
- Future Windows support needs a separate task tray implementation.
- Startup and background sync behavior must account for menu bar residency.

---

## ADR-016: Exclude GitHub Enterprise Server from MVP

**Status:** Accepted

### Context

The target organization usage is `github.com/company`, which corresponds to GitHub Enterprise Cloud organization usage, not GitHub Enterprise Server with a custom host.

### Decision

MVP targets:

- GitHub.com personal account
- GitHub.com organizations

MVP does not support GitHub Enterprise Server custom hosts.

### Consequences

- API base URL can default to `https://api.github.com`.
- SAML SSO authorization errors for organizations should be displayed clearly.
- Custom enterprise host settings are deferred.
- The app can still model host/API URL internally if useful, but full compatibility testing is not required.

---

## ADR-017: Exclude CI Failed Detection from MVP

**Status:** Accepted

### Context

CI/check status detection may require additional API calls and broader permissions depending on repository visibility and metadata needs.

### Decision

Do not implement CI Failed detection in MVP.

### Consequences

- MVP remains limited to notification reasons available from the Notifications API.
- The initial tabs exclude CI Failed.
- CI-related features can be revisited if the app later opts into enhanced metadata.
- `repo` scope remains unnecessary for MVP.

---

## ADR-018: Exclude Dark Mode Requirement from MVP

**Status:** Accepted

### Context

Dark mode is not required for the initial version.

### Decision

Do not require dark mode support in MVP.

### Consequences

- UI theming complexity is reduced.
- Avalonia theme defaults may still support system appearance depending on implementation.
- Explicit dark-mode polish is deferred.

---

## ADR-023: Packaging Is Desired but Distribution Strategy Is Deferred

**Status:** Deferred

### Context

The user wants installer/dmg eventually, but initial distribution and update strategy are undecided.

### Decision

Defer distribution strategy.

Desired future outputs:

- macOS `.dmg` or app bundle
- Windows installer

Undecided:

- Automatic updates
- Code signing
- macOS notarization
- Release channel

### Consequences

- Initial development can use local builds.
- Packaging investigation is a planned phase.
- Public OSS development does not imply production-grade distribution on day one.
