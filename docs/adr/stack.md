# Technology Stack

Language, UI framework, architecture, and libraries. See [ADR.md](../../ADR.md) for the index and the status legend.

---

## ADR-001: Use C# and .NET 10

**Status:** Accepted

### Context

Ghuboon is intended to be a desktop application for macOS first, with future Windows support. The implementation language should fit desktop application development, cross-platform packaging, and long-term maintainability.

### Decision

Use **C#** and **.NET 10**.

### Consequences

- The application can use the modern .NET ecosystem.
- Cross-platform desktop GUI frameworks such as Avalonia are available.
- The project can remain within a single language/runtime for UI, API access, local persistence, and background sync.
- .NET 10 compatibility should be checked across Avalonia, SQLite, SQLCipher-compatible packages, and packaging tools.

---

## ADR-002: Use Avalonia for the Desktop UI

**Status:** Accepted

### Context

Ghuboon targets macOS first and Windows later. WPF and WinUI are Windows-focused. .NET MAUI is cross-platform but less attractive for a desktop-first timeline client. The app needs a dense, desktop-oriented UI.

### Decision

Use **Avalonia UI**.

### Consequences

- macOS and Windows can share most UI implementation.
- MVVM patterns are naturally supported.
- The UI can be designed as a dense desktop timeline rather than a mobile-style interface.
- Platform-specific features such as macOS menu bar residency and future Windows task tray support still require dedicated implementation.

---

## ADR-003: Use MVVM Architecture

**Status:** Accepted

### Context

The application has a stateful UI: timeline items, tabs, filters, search, sync state, read state, and notification state.

### Decision

Use **MVVM** as the UI architecture.

### Consequences

- UI state can be tested separately from Avalonia views.
- Timeline behavior, selection, filtering, and read-state transitions can be modeled in ViewModels.
- The application can separate presentation logic from GitHub API access, storage, credentials, and notifications.

---

## ADR-009: Use HttpClient Instead of Octokit.NET

**Status:** Accepted

### Context

Ghuboon mainly needs a small subset of the GitHub REST API: notifications, notification thread read state, and user validation.

### Decision

Use **HttpClient** directly rather than Octokit.NET for MVP.

### Consequences

- API calls remain explicit and easy to audit.
- Authentication, ETag, rate limit, and error handling are controlled directly.
- More boilerplate is required.
- If the API surface grows significantly, Octokit.NET can be reconsidered.

---

## ADR-010: Use SQLite + Dapper for Local Cache

**Status:** Accepted

### Context

The app needs a local cache for notifications, repositories, accounts, sync state, ETags, UI state, and read state.

### Decision

Use **SQLite** for local persistence and **Dapper** for data access.

### Consequences

- The persistence layer remains lightweight.
- SQL remains explicit.
- Migrations must be implemented.
- The schema should support multiple accounts even though the MVP UI supports one account.

---

## ADR-012: Use Serilog for Structured Logging

**Status:** Accepted

### Context

The app needs diagnostics for sync failures, API errors, database issues, and platform-specific behavior.

### Decision

Use **Serilog** for structured logging.

### Consequences

- Logs can include structured events and error categories.
- A redaction layer is mandatory.
- Logs must never contain PATs, Authorization headers, credential references that expose secrets, or raw request headers.
