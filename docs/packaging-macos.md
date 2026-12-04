# Ghuboon Packaging: macOS

The macOS path of the [packaging investigation](packaging.md). Every step builds on the self-contained `dotnet publish` output described there.

## App bundle layout

A macOS `.app` is just a directory with a specific structure:

```text
Ghuboon.app/
  Contents/
    Info.plist
    MacOS/
      Ghuboon            # the published executable
      ... runtime files, dylibs
    Resources/
      AppIcon.icns
      ... other bundled resources
    PkgInfo              # optional, "APPL????"
```

Two practical ways to produce this:

### Option A: `dotnet-bundle` (recommended for first cut)

[`dotnet-bundle`](https://github.com/egramtel/dotnet-bundle) is a global tool
that wraps `dotnet publish` and assembles a `.app`.

```bash
dotnet tool install --global dotnet-bundle

dotnet restore -r osx-arm64
dotnet msbuild src/Ghuboon.App -t:BundleApp \
  -p:RuntimeIdentifier=osx-arm64 \
  -p:Configuration=Release \
  -p:UseAppHost=true \
  -p:CFBundleName=Ghuboon \
  -p:CFBundleDisplayName=Ghuboon \
  -p:CFBundleIdentifier=com.ochanuco.ghuboon \
  -p:CFBundleVersion=0.1.0 \
  -p:CFBundleShortVersionString=0.1.0 \
  -p:NSHighResolutionCapable=true
```

Pros: declarative, integrates with MSBuild, surface area is small.
Cons: maintenance has been slow; we still need a manual `Info.plist` for
LSUIElement/LSBackgroundOnly tuning, icon embedding, and entitlements.

### Option B: Manual bundle script

A short shell script in `scripts/package-macos.sh` (out of scope for this doc)
can:

1. Run `dotnet publish -r osx-arm64 -c Release --self-contained -o build/staging`.
2. Create the directory tree.
3. Copy the publish output into `Contents/MacOS/`.
4. Drop a hand-written `Info.plist` into `Contents/`.
5. Drop `AppIcon.icns` into `Contents/Resources/`.
6. `chmod +x Contents/MacOS/Ghuboon`.
7. (Optionally) sign and notarize.

This is the most flexible and is recommended once the app reaches beta.

## Minimal `Info.plist`

Ghuboon is a menu-bar resident app per [ADR-015](adr/scope.md#adr-015-use-macos-menu-bar-residency-for-mvp), but it also has
a real main window. Two flags are relevant:

- `LSUIElement=true` — hides the Dock icon and the app menu bar entirely.
  This is wrong for Ghuboon: we still want a focusable main window with a
  proper menu bar when the user opens it.
- `LSBackgroundOnly=true` — makes the app a non-UI background process. Even
  more wrong: the app cannot present any UI at all.

The right balance for "menu bar + main window" is to omit both flags and rely
on the menu bar item we register via Avalonia's `TrayIcon` (or a native
`NSStatusItem` bridge). The Dock icon will still show while the window is
visible; that is acceptable for MVP and matches apps like GitHub Desktop and
VS Code.

Re-evaluate `LSUIElement=true` if we add an explicit "hide Dock icon"
preference; that flag can be toggled at runtime via `TransformProcessType`,
but doing so during MVP is over-scope.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>CFBundleName</key>
  <string>Ghuboon</string>
  <key>CFBundleDisplayName</key>
  <string>Ghuboon</string>
  <key>CFBundleIdentifier</key>
  <string>com.ochanuco.ghuboon</string>
  <key>CFBundleExecutable</key>
  <string>Ghuboon</string>
  <key>CFBundleIconFile</key>
  <string>AppIcon</string>
  <key>CFBundlePackageType</key>
  <string>APPL</string>
  <key>CFBundleShortVersionString</key>
  <string>0.1.0</string>
  <key>CFBundleVersion</key>
  <string>0.1.0</string>
  <key>LSMinimumSystemVersion</key>
  <string>13.0</string>
  <key>NSHighResolutionCapable</key>
  <true/>
  <key>NSPrincipalClass</key>
  <string>NSApplication</string>
  <key>NSSupportsAutomaticTermination</key>
  <false/>
  <key>NSSupportsSuddenTermination</key>
  <false/>
  <key>CFBundleURLTypes</key>
  <array/>
  <key>NSUserNotificationsUsageDescription</key>
  <string>Ghuboon shows notifications for high-priority GitHub events.</string>
</dict>
</plist>
```

Notes:

- No `LSUIElement` and no `LSBackgroundOnly` — see discussion above.
- `LSMinimumSystemVersion` `13.0` aligns with what .NET 10 / Avalonia
  actually support; bump if testing reveals lower-version regressions.
- `NSUserNotificationsUsageDescription` is optional but useful preparation
  for [ADR-021](adr/timeline.md#adr-021-use-os-notifications-for-high-priority-reasons-only) (OS notifications for high-priority reasons).

## Universal binary (arm64 + x64)

For a single bundle that runs on both Apple Silicon and Intel:

```bash
# 1. Publish for both RIDs
dotnet publish src/Ghuboon.App -c Release -r osx-arm64 \
  --self-contained -o publish/osx-arm64
dotnet publish src/Ghuboon.App -c Release -r osx-x64 \
  --self-contained -o publish/osx-x64

# 2. Stage one bundle copied from arm64
mkdir -p Ghuboon.app/Contents/MacOS Ghuboon.app/Contents/Resources
cp -R publish/osx-arm64/* Ghuboon.app/Contents/MacOS/

# 3. Replace the main executable with a fat binary
lipo -create \
  publish/osx-arm64/Ghuboon \
  publish/osx-x64/Ghuboon \
  -output Ghuboon.app/Contents/MacOS/Ghuboon

# 4. Replace each native dylib with a fat version (dlopen-ed libs included)
for arm in publish/osx-arm64/*.dylib; do
  name=$(basename "$arm")
  intel="publish/osx-x64/$name"
  if [ -f "$intel" ]; then
    lipo -create "$arm" "$intel" \
      -output "Ghuboon.app/Contents/MacOS/$name"
  fi
done

# 5. Verify
file Ghuboon.app/Contents/MacOS/Ghuboon
# expect: Mach-O universal binary with 2 architectures
```

For MVP we can ship arm64-only (the user's primary target) and add a
universal build only if Intel testers materialize. TODO:

- [ ] Decide arm64-only vs universal for first beta.
- [ ] Audit native deps such as `libe_sqlcipher.dylib`, `libHarfBuzzSharp.dylib`,
  `libSkiaSharp.dylib`, `libAvaloniaNative.dylib` so the loop above
  covers everything.

## `.dmg` distribution

### `create-dmg` (Homebrew, recommended)

[`create-dmg`](https://github.com/create-dmg/create-dmg) wraps `hdiutil` and
AppleScript window layout into one command:

```bash
brew install create-dmg

create-dmg \
  --volname "Ghuboon" \
  --window-pos 200 120 \
  --window-size 600 400 \
  --icon-size 100 \
  --icon "Ghuboon.app" 175 190 \
  --hide-extension "Ghuboon.app" \
  --app-drop-link 425 190 \
  "Ghuboon-0.1.0.dmg" \
  "Ghuboon.app"
```

Pros: deterministic, scriptable, no GUI required. Works in CI.
Cons: AppleScript window layout fails silently if the build environment lacks
display access; build on a real macOS runner, not a headless container.

### Plain `hdiutil`

For total control:

```bash
hdiutil create -volname "Ghuboon" \
  -srcfolder Ghuboon.app \
  -ov \
  -format UDZO \
  Ghuboon-0.1.0.dmg
```

This skips the styled background/Applications shortcut but is enough for
internal alpha distribution.

## Code signing

Required for any user who is not a developer. Without it, macOS Gatekeeper
blocks the app and the user has to right-click → Open or remove the
quarantine attribute.

### Apple Developer prerequisites

- Apple Developer Program membership ($99/yr).
- Developer ID Application certificate (for distribution outside the App
  Store) generated via Xcode or [developer.apple.com](https://developer.apple.com).
- App-specific password or App Store Connect API key for `notarytool`.

### Signing flow

```bash
# 1. Sign every Mach-O inside the bundle (deep), with hardened runtime
codesign --force --deep --options runtime --timestamp \
  --entitlements scripts/entitlements.plist \
  --sign "Developer ID Application: Your Name (TEAMID)" \
  Ghuboon.app

# 2. Verify
codesign --verify --deep --strict --verbose=2 Ghuboon.app
spctl --assess --type execute --verbose Ghuboon.app
```

### Hardened runtime entitlements

Hardened runtime is required for notarization. Start minimal and only add
what runtime actually needs:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <!-- .NET JIT and Avalonia/Skia need executable pages -->
  <key>com.apple.security.cs.allow-jit</key>
  <true/>
  <key>com.apple.security.cs.allow-unsigned-executable-memory</key>
  <true/>
  <!-- Outbound HTTPS to api.github.com -->
  <key>com.apple.security.network.client</key>
  <true/>
  <!-- Avoid disabling library validation unless we hit a load failure -->
</dict>
</plist>
```

Trim this list once we confirm what each entitlement actually unlocks. .NET
on macOS is well-known to need `allow-jit`; `allow-unsigned-executable-memory`
is sometimes also needed for Avalonia. Validate empirically.

## Notarization

Required so that Gatekeeper will permit the app on first launch without
warnings.

```bash
# 1. Zip the bundle (notarytool wants a flat archive)
ditto -c -k --sequesterRsrc --keepParent Ghuboon.app Ghuboon.zip

# 2. Submit and wait
xcrun notarytool submit Ghuboon.zip \
  --apple-id "you@example.com" \
  --team-id "TEAMID" \
  --password "@keychain:AC_PASSWORD" \
  --wait

# 3. Staple the notarization ticket onto the .app and the .dmg
xcrun stapler staple Ghuboon.app
xcrun stapler staple Ghuboon-0.1.0.dmg

# 4. Verify
xcrun stapler validate Ghuboon.app
spctl --assess --type execute --verbose Ghuboon.app
```

Notes:

- Use an [App Store Connect API key](https://developer.apple.com/documentation/appstoreconnectapi)
  in CI (`--key`, `--key-id`, `--issuer`) instead of an app-specific password.
- Notarization can take anywhere from 30 seconds to 30 minutes; build CI with
  generous timeouts.

## macOS auto-update

- [Sparkle](https://sparkle-project.org/) is the macOS standard, but it is
  Swift/Objective-C and embeds itself as an `NSObject`. There is no first-class
  .NET binding. Marshaling it through P/Invoke is possible but high-effort.
- [Squirrel.Mac](https://github.com/Squirrel/Squirrel.Mac) is unmaintained and
  similarly ObjC-bound.
- [Velopack](https://github.com/velopack/velopack) supports macOS as of late
  2024 and is the only practical .NET-friendly option. Production maturity on
  macOS is still less than on Windows; revisit before committing.
- Recommendation: **defer auto-update until v1.0**. For pre-v1, ship a
  notification-on-startup that points users to the GitHub Releases page.
