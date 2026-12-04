# Authentication and Security

How Ghuboon authenticates to GitHub and protects tokens and cached data. See [ADR.md](../../ADR.md) for the index and the status legend.

---

## ADR-006: Use Classic PAT Instead of OAuth, GitHub App, or 1Password Integration

**Status:** Accepted

### Context

OAuth and GitHub App authentication can be more user-friendly but add complexity and may be awkward for organization or enterprise-managed environments. The user also considered 1Password integration, but no official .NET SDK path was selected for MVP.

### Decision

Use **classic Personal Access Token** authentication for MVP.

Do not implement:

- OAuth
- GitHub App authentication
- 1Password CLI/SDK integration
- Fine-grained PAT as the primary path

### Consequences

- Authentication is simple and predictable.
- The user is responsible for creating and rotating the PAT.
- Security handling becomes critical.
- The app must clearly guide the user to use minimal scopes.

---

## ADR-007: Store PAT in the OS Credential Store

**Status:** Accepted

### Context

PAT leakage is a major concern. The token must not be stored in SQLite, plain config files, logs, or crash reports.

### Decision

Store PATs only in the OS credential store.

- macOS: Keychain
- Windows: Windows Credential Manager

SQLite stores only a credential reference key, not the PAT itself.

### Consequences

- The application avoids storing secrets in its local database.
- Token access remains platform-specific.
- Credential storage abstraction is required.
- Token values must never be logged or shown after saving.

---

## ADR-008: Use `notifications` Scope Only for MVP

**Status:** Accepted

### Context

Ghuboon is designed to list and manage notifications, then open details on GitHub.com. Broader `repo` scope increases the blast radius of PAT leakage.

### Decision

Recommend **classic PAT with `notifications` scope** for MVP.

Do not require `repo` scope in MVP.

### Consequences

- The app minimizes required token permissions.
- Private repository PR/Issue detailed metadata may not be available through API.
- MVP avoids CI/check details and rich PR/Issue metadata.
- Future enhanced metadata features may require a separate opt-in decision.

---

## ADR-011: Encrypt SQLite Database with a SQLCipher-Compatible Approach

**Status:** Accepted

### Context

The local database stores private repository names, PR/Issue titles, raw GitHub notification JSON, and local read state. Although PATs are not stored in SQLite, the notification data itself may be sensitive.

### Decision

Encrypt SQLite using a **SQLCipher-compatible approach**.

The database encryption key is generated on first launch and stored in the OS credential store.

### Consequences

- Local notification metadata is protected at rest.
- The app depends on a SQLite encryption library that must work on .NET 10, macOS, and future Windows builds.
- Startup requires retrieving the DB key from the OS credential store.
- Key rotation and recovery are deferred.

---

## ADR-024: Develop in a Public Repository

**Status:** Accepted

### Context

The project starts as self-use but may become OSS.

### Decision

Develop in a **public repository**.

### Consequences

- No secrets, PATs, private organization names, or sample private notification payloads may be committed.
- Fixtures must be synthetic or sanitized.
- Logs and raw JSON samples used in tests must be redacted.
- Security-related defaults should assume public scrutiny.
