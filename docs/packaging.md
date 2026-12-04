# Ghuboon Packaging Investigation

Status: investigation only. Implementation is intentionally deferred per
[ADR-023](adr/scope.md#adr-023-packaging-is-desired-but-distribution-strategy-is-deferred) until at least the first beta. This document captures the
distribution paths that fit Ghuboon's stack
([ADR-001](adr/stack.md#adr-001-use-c-and-net-10): C# / .NET 10, [ADR-002](adr/stack.md#adr-002-use-avalonia-for-the-desktop-ui): Avalonia,
[ADR-015](adr/scope.md#adr-015-use-macos-menu-bar-residency-for-mvp): macOS first) and identifies the lowest-friction path
forward.

The MVP can still be run from `dotnet run` against the `Ghuboon.App` project.
Nothing in this document needs to land before MVP feature work is complete.

## Prerequisites

- .NET SDK `10.0.x` (current LTS-track per [ADR-001](adr/stack.md#adr-001-use-c-and-net-10)). Verify with:

  ```bash
  dotnet --version
  # expect 10.0.x
  ```

- macOS 13+ on Apple Silicon for the macOS path.
- Windows 10 22H2 / Windows 11 for the Windows path (deferred — see ADR-015).
- Xcode Command Line Tools (`xcode-select --install`) for `codesign`,
  `xcrun notarytool`, `hdiutil`, `lipo`, `plutil`.
- Homebrew for `create-dmg` and other helpers.

## Foundation: `dotnet publish`

Both platforms build on top of `dotnet publish` from `src/Ghuboon.App`.

```bash
# macOS Apple Silicon
dotnet publish src/Ghuboon.App \
  -c Release \
  -r osx-arm64 \
  --self-contained true \
  -o publish/osx-arm64

# macOS Intel
dotnet publish src/Ghuboon.App \
  -c Release \
  -r osx-x64 \
  --self-contained true \
  -o publish/osx-x64

# Windows x64 (deferred)
dotnet publish src/Ghuboon.App \
  -c Release \
  -r win-x64 \
  --self-contained true \
  -o publish/win-x64
```

`--self-contained true` ships the .NET runtime so users do not need to
install .NET 10. It is the recommended default for Avalonia desktop apps
because the runtime story across macOS and Windows is otherwise inconsistent.

### Trim and AOT

- `PublishTrimmed=true` is **not** recommended for first releases. Avalonia
  has reflection paths (XAML loader, styles, data templates) that do not trim
  cleanly; users have reported missing types at runtime. Re-evaluate once
  Avalonia 12+ ships verified trim annotations.
- `PublishAot=true` is similarly off the table for now. Some of our
  dependencies (Dapper expression trees, SQLitePCLRaw bundle initialization)
  are AOT-hostile. Revisit post-MVP.
- Ship untrimmed, self-contained publishes. Expect ~80–110 MB per platform
  before compression.

### SQLite + SQLCipher native libraries

Per [ADR-011](adr/security.md#adr-011-encrypt-sqlite-database-with-a-sqlcipher-compatible-approach), the database is encrypted using a SQLCipher-compatible
build. The `.NET` packaging story for this is the most fragile piece of the
publish output:

- `Microsoft.Data.Sqlite` by itself does not ship an encryption-capable
  native library. Ghuboon uses `SQLitePCLRaw.bundle_e_sqlcipher`, an
  unofficial SQLCipher build bundled by the SQLitePCLRaw maintainers, so the
  native library has to travel with the publish output.
- Verify after publish that the appropriate native binary is present:

  ```bash
  # macOS arm64
  ls publish/osx-arm64/runtimes/osx-arm64/native/ 2>/dev/null \
    || ls publish/osx-arm64/ | grep -E 'libe_sqlcipher|libsqlcipher'

  # Windows x64
  dir publish\win-x64\runtimes\win-x64\native
  ```

- TODO:
  - [ ] Add a publish-time smoke test that opens the encrypted DB to catch
        missing native binaries before users do.

## Platform guides

- [macOS](packaging-macos.md): app bundle, `Info.plist`, universal binary, `.dmg`, code signing, notarization, and auto-update.
- [Windows](packaging-windows.md): installer options, code signing, and auto-update.

## Cross-platform tooling notes

- `dotnet publish --self-contained true` is the single foundation for both
  platforms.
- Trim/AOT: leave `PublishTrimmed=false`, `PublishAot=false`. See foundation
  section.
- Native deps (SQLCipher, Skia, HarfBuzz, AvaloniaNative): always validate
  the publish output contains the expected RID-specific binaries before
  packaging.
- Single-file publishing (`PublishSingleFile=true`) is **not** recommended.
  Avalonia + SQLitePCLRaw single-file extraction has historically been
  fragile; troubleshooting beats the marginal disk savings.
- Version source-of-truth: a `Directory.Build.props` setting
  `<AssemblyInformationalVersion>` driven from a single tag or env var
  (`GHUBOON_VERSION`) is the cleanest path. Open question below.

## Recommended path forward

Ranked, smallest viable step first:

1. **macOS dev build**: `dotnet publish -r osx-arm64 -c Release --self-contained`
   plus a manual `.app` bundle script (`scripts/package-macos.sh`). Viable
   today, no Apple Developer account required.
2. **`.dmg` recipe**: `create-dmg` against the unsigned `.app`. Ship to early
   testers with documented "right-click → Open" gatekeeper bypass.
3. **Apple Developer + Developer ID** when first public beta is ready. Add
   `codesign --options runtime --timestamp --deep` and `notarytool submit`
   to the pipeline, and `stapler staple` both `.app` and `.dmg`.
4. **Windows path**: ignore until Phase 17+. When picked up, start with Inno
   Setup against `dotnet publish -r win-x64`.
5. **Auto-update**: punt entirely until v1.0. Until then, surface a
   "new release available" hint that links to GitHub Releases.

## Open questions / next steps

- [ ] Bundle ID convention. Proposal: `com.ochanuco.ghuboon`. Confirm before
  first signed build, because changing it later breaks Keychain entries per
  [ADR-007](adr/security.md#adr-007-store-pat-in-the-os-credential-store) / [ADR-011](adr/security.md#adr-011-encrypt-sqlite-database-with-a-sqlcipher-compatible-approach).
- [ ] Version source-of-truth. Proposal: `Directory.Build.props` with
  `<AssemblyInformationalVersion>` derived from a Git tag or
  `GHUBOON_VERSION` env var, fed into `CFBundleShortVersionString` and
  Inno Setup's `AppVersion`.
- [ ] Release hosting. Proposal: GitHub Releases (free, integrates with the
  public repo per [ADR-024](adr/security.md#adr-024-develop-in-a-public-repository), provides stable URLs for any
  future auto-update manifest).
- [ ] macOS Catalyst / Mac App Store: Avalonia does not support Catalyst
  directly. Ignore for MVP; revisit only if MAS distribution becomes a
  product requirement.
- [ ] Native binary inventory: enumerate every dylib/so/dll under
  `runtimes/<RID>/native/` so packaging scripts catch them all.
- [ ] CI runner choice for macOS notarization (GitHub-hosted `macos-14` is
  adequate; verify `notarytool` and `create-dmg` availability).
- [ ] Decide arm64-only vs universal for first beta.

## Out of scope for this document

- Auto-update implementation (deferred until v1.0).
- Final installer art / branding (icons, DMG background, EULA text).
- Crash reporting (Sentry, App Center). [ADR-012](adr/stack.md#adr-012-use-serilog-for-structured-logging) covers
  structured logging only; remote crash telemetry is a separate decision.
- Linux distribution. Not on the roadmap.
- Microsoft Store / Mac App Store distribution.

## References

- Apple: [Notarizing macOS software before distribution](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution)
- Apple: [Hardened Runtime entitlements](https://developer.apple.com/documentation/security/hardened_runtime)
- Apple: [Information Property List Key Reference](https://developer.apple.com/documentation/bundleresources/information_property_list)
- `create-dmg`: <https://github.com/create-dmg/create-dmg>
- `dotnet-bundle`: <https://github.com/egramtel/dotnet-bundle>
- Inno Setup: <https://jrsoftware.org/isinfo.php>
- WiX Toolset 5: <https://wixtoolset.org/>
- MSIX overview: <https://learn.microsoft.com/en-us/windows/msix/>
- Velopack: <https://github.com/velopack/velopack>
- .NET runtime identifiers: <https://learn.microsoft.com/en-us/dotnet/core/rid-catalog>
