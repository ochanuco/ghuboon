# ADR.md

# Ghuboon Architecture Decision Records

This document indexes the architectural decisions for **Ghuboon**, a Tween-like timeline client for GitHub notifications. Each decision lives in a topic file under [`docs/adr/`](docs/adr/).

## Project Context

Ghuboon is a desktop application for skimming GitHub Pull Request / Issue notifications in an ALL timeline, then opening important items on GitHub.com.

The application does **not** aim to replace GitHub.com. Detailed review, commenting, diff viewing, CI log inspection, and issue editing are delegated to GitHub.com.

## Status Legend

- Accepted: decided and used as project direction
- Deferred: intentionally postponed
- Rejected: explicitly not chosen for MVP

## Decisions

| ADR | Topic file |
|-----|------------|
| [ADR-001: Use C# and .NET 10](docs/adr/stack.md#adr-001-use-c-and-net-10) | Technology Stack |
| [ADR-002: Use Avalonia for the Desktop UI](docs/adr/stack.md#adr-002-use-avalonia-for-the-desktop-ui) | Technology Stack |
| [ADR-003: Use MVVM Architecture](docs/adr/stack.md#adr-003-use-mvvm-architecture) | Technology Stack |
| [ADR-004: Use a Tween-like ALL Timeline as the Primary UI](docs/adr/timeline.md#adr-004-use-a-tween-like-all-timeline-as-the-primary-ui) | Timeline Behavior |
| [ADR-005: Delegate Detailed PR/Issue Viewing to GitHub.com](docs/adr/timeline.md#adr-005-delegate-detailed-prissue-viewing-to-githubcom) | Timeline Behavior |
| [ADR-006: Use Classic PAT Instead of OAuth, GitHub App, or 1Password Integration](docs/adr/security.md#adr-006-use-classic-pat-instead-of-oauth-github-app-or-1password-integration) | Authentication and Security |
| [ADR-007: Store PAT in the OS Credential Store](docs/adr/security.md#adr-007-store-pat-in-the-os-credential-store) | Authentication and Security |
| [ADR-008: Use `notifications` Scope Only for MVP](docs/adr/security.md#adr-008-use-notifications-scope-only-for-mvp) | Authentication and Security |
| [ADR-009: Use HttpClient Instead of Octokit.NET](docs/adr/stack.md#adr-009-use-httpclient-instead-of-octokitnet) | Technology Stack |
| [ADR-010: Use SQLite + Dapper for Local Cache](docs/adr/stack.md#adr-010-use-sqlite--dapper-for-local-cache) | Technology Stack |
| [ADR-011: Encrypt SQLite Database with a SQLCipher-Compatible Approach](docs/adr/security.md#adr-011-encrypt-sqlite-database-with-a-sqlcipher-compatible-approach) | Authentication and Security |
| [ADR-012: Use Serilog for Structured Logging](docs/adr/stack.md#adr-012-use-serilog-for-structured-logging) | Technology Stack |
| [ADR-013: Design Database for Multiple Accounts While MVP UI Supports One Account](docs/adr/scope.md#adr-013-design-database-for-multiple-accounts-while-mvp-ui-supports-one-account) | Platform and MVP Scope |
| [ADR-014: Mark Notification as Read When Timeline Item Receives Focus/Selection](docs/adr/timeline.md#adr-014-mark-notification-as-read-when-timeline-item-receives-focusselection) | Timeline Behavior |
| [ADR-015: Use macOS Menu Bar Residency for MVP](docs/adr/scope.md#adr-015-use-macos-menu-bar-residency-for-mvp) | Platform and MVP Scope |
| [ADR-016: Exclude GitHub Enterprise Server from MVP](docs/adr/scope.md#adr-016-exclude-github-enterprise-server-from-mvp) | Platform and MVP Scope |
| [ADR-017: Exclude CI Failed Detection from MVP](docs/adr/scope.md#adr-017-exclude-ci-failed-detection-from-mvp) | Platform and MVP Scope |
| [ADR-018: Exclude Dark Mode Requirement from MVP](docs/adr/scope.md#adr-018-exclude-dark-mode-requirement-from-mvp) | Platform and MVP Scope |
| [ADR-019: Include Repo Filter and Search in MVP](docs/adr/timeline.md#adr-019-include-repo-filter-and-search-in-mvp) | Timeline Behavior |
| [ADR-020: Use 5-Minute Sync Interval](docs/adr/timeline.md#adr-020-use-5-minute-sync-interval) | Timeline Behavior |
| [ADR-021: Use OS Notifications for High-Priority Reasons Only](docs/adr/timeline.md#adr-021-use-os-notifications-for-high-priority-reasons-only) | Timeline Behavior |
| [ADR-022: Cache Notifications for 30 Days](docs/adr/timeline.md#adr-022-cache-notifications-for-30-days) | Timeline Behavior |
| [ADR-023: Packaging Is Desired but Distribution Strategy Is Deferred](docs/adr/scope.md#adr-023-packaging-is-desired-but-distribution-strategy-is-deferred) | Platform and MVP Scope |
| [ADR-024: Develop in a Public Repository](docs/adr/security.md#adr-024-develop-in-a-public-repository) | Authentication and Security |
