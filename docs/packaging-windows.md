# Ghuboon Packaging: Windows

The Windows path of the [packaging investigation](packaging.md).

Windows support is post-MVP per [ADR-015](adr/scope.md#adr-015-use-macos-menu-bar-residency-for-mvp). This section captures
options so the eventual Phase 17+ work can move quickly.

## Installer options

| Tool       | License   | Output  | Strengths                                       | Weaknesses                                  |
|------------|-----------|---------|-------------------------------------------------|---------------------------------------------|
| Inno Setup | Free      | `.exe`  | Simple Pascal-like script; great UX defaults    | Not store-friendly; older UI feel           |
| MSIX       | Free      | `.msix` | Modern, sandboxed, store distribution           | More restrictive runtime; needs MakeAppx    |
| WiX 5      | Free/OSS  | `.msi`  | Production-grade, group-policy installable      | XML-heavy; learning curve                   |

### Inno Setup (recommended first cut)

Lowest friction. Authoring a small `.iss` script is enough:

```ini
[Setup]
AppId={{REPLACE-WITH-GUID}}
AppName=Ghuboon
AppVersion=0.1.0
DefaultDirName={autopf}\Ghuboon
DefaultGroupName=Ghuboon
OutputBaseFilename=Ghuboon-Setup-0.1.0
Compression=lzma2
SolidCompression=yes
ArchitecturesInstallIn64BitMode=x64compatible

[Files]
Source: "publish\win-x64\*"; DestDir: "{app}"; Flags: recursesubdirs

[Icons]
Name: "{group}\Ghuboon"; Filename: "{app}\Ghuboon.exe"
Name: "{commondesktop}\Ghuboon"; Filename: "{app}\Ghuboon.exe"; Tasks: desktopicon

[Tasks]
Name: "desktopicon"; Description: "Create a desktop icon"; GroupDescription: "Additional icons:"
```

Build with `iscc Ghuboon.iss`.

### MSIX

Better long-term story (sandboxing, clean uninstall, Microsoft Store). Requires:

- An `AppxManifest.xml`.
- `MakeAppx pack` to assemble.
- `signtool sign` with a code-signing certificate (self-signed for sideload
  testing; CA-issued for distribution).

Worth revisiting once we want Microsoft Store presence.

### WiX 5

Use only if we hit Inno Setup limitations (per-user install, complex MSI
upgrade rules, group policy deployment).

## Windows code signing

- Authenticode certificate from a CA: DigiCert, Sectigo, SSL.com, etc.
- Standard OV cert: ~$200/yr; SmartScreen reputation builds slowly (~30 days
  of installs).
- EV cert: ~$300–$500/yr; instant SmartScreen reputation; requires a hardware
  token (USB) per the 2023 CA/B baseline change. Cloud HSM signing
  (Azure Key Vault, DigiCert KeyLocker) is now the practical path for CI.
- Sign with `signtool`:

  ```powershell
  signtool sign /tr http://timestamp.digicert.com /td sha256 ^
    /fd sha256 /a Ghuboon.exe
  signtool sign /tr http://timestamp.digicert.com /td sha256 ^
    /fd sha256 /a Ghuboon-Setup-0.1.0.exe
  ```

- Recommendation: skip code signing entirely for the first internal alpha;
  sign once a cert is provisioned for beta.

## Windows auto-update

- [Velopack](https://github.com/velopack/velopack) (formerly Squirrel.Windows
  successor) is the most ergonomic .NET option. Supports delta updates,
  background download, and a one-line API:

  ```csharp
  var mgr = new UpdateManager("https://example.com/ghuboon-releases");
  var updateInfo = await mgr.CheckForUpdatesAsync();
  ```

- Built-in Windows auto-update via MSIX is also possible if we go the MSIX
  route (App Installer + `<UpdateSettings>`).
- Recommendation: **defer until v1.0**, same as macOS.
