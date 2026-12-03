# packaging/windows

## Overview
The `packaging/windows` directory implements the Windows release packaging, Authenticode signing, WiX v4/v5 MSI authoring, nightly GUI archive building, and automated MSI installation-policy verification for VectorCraft. `package.ps1` orchestrates compiling statically linked MSVC binaries (`+crt-static`), validating their PE headers (and delegating `-Nightly` runs to `nightly.ps1`), staging documentation and licenses, generating custom installer bitmap art, building the dual-scope MSI via `vectorcraft.wxs`, validating the compiled MSI with `check-install-policy.ps1`, and producing a `-portable.zip` archive alongside the MSI. `nightly.ps1` builds the secret-free `x64` Windows GUI-only intermediate archive (`vectorcraft-<version>-windows-x86_64-nightly.unsigned.zip`) for downstream signing.

`sign.ps1` abstracts Authenticode signing via `signtool.exe`, supporting either a base64-encoded `.pfx` certificate or Azure Trusted Signing (fetching and hash-verifying `Microsoft.Trusted.Signing.Client`), while gracefully skipping signing when credentials are absent for local/test builds. `check-install-policy.ps1` inspects the compiled MSI database against `install-policy.json` using Windows Installer COM APIs in safe mode (`OpenPackage(..., 1)`) to verify per-user/per-machine scope switching, folder preservation, custom action sequencing, UI elevation-shield parity, and registry registration without installing anything.

## Interface
- [package.ps1:Arch] String parameter ('x64', 'x86', 'arm64', default 'x64') selecting the Windows MSVC build architecture
- [package.ps1:SkipBuild] Switch parameter to package prebuilt binaries without running cargo build
- [package.ps1:Nightly] / [package.ps1:BuildOnly] Switch parameters delegating nightly builds to `nightly.ps1` (`-BuildOnly` requires `-Nightly`)
- [package.ps1:Invoke-Native] Helper running a scriptblock and throwing on non-zero $LASTEXITCODE
- [package.ps1:Get-PeHeader] Reads COFF Machine and optional header Subsystem fields from a PE binary
- [package.ps1:New-InstallerArt] Generates 24-bit BMP banner (493x58) and dialog (493x312) artwork from the PNG app icon
- [nightly.ps1:Get-NightlyArchiveSpec] / [nightly.ps1:Assert-NightlySource] / [nightly.ps1:Get-NightlySourceState] / [nightly.ps1:Assert-NightlyFlavor] / [nightly.ps1:Copy-NightlyNotices] Functions (exposed via `-FunctionsOnly`) validating Windows x86_64 nightly-v1 archive contracts and clean git/source identity
- [sign.ps1:Files] Mandatory remaining-arguments parameter specifying file paths to Authenticode-sign (unless `-CheckOnly` or `-CheckBuildEnvironment` is used)
- [sign.ps1:Required] Switch parameter requiring signing credentials (`WINDOWS_CERTIFICATE` or `AZURE_*`) and verifying each signed file via `Assert-AuthenticodeSignature`
- [sign.ps1:CheckOnly] Switch parameter validating signing configuration without requiring or signing `$Files`
- [sign.ps1:CheckBuildEnvironment] Switch parameter verifying that no signing credential env vars (`WINDOWS_CERTIFICATE`, `WINDOWS_CERTIFICATE_PASSWORD`, `AZURE_*`) are set during compilation
- [sign.ps1:Assert-AuthenticodeSignature] Helper asserting `$Signature.Status -ceq 'Valid'` and non-null `SignerCertificate`, throwing otherwise
- [sign.ps1:Write-Warn] Emits a GitHub Actions ::warning:: annotation or PowerShell Write-Warning message
- [sign.ps1:Write-Note] Emits a GitHub Actions `::notice::` annotation or `Write-Output` message
- [sign.ps1:Find-SignTool] Locates signtool.exe via SIGNTOOL env var, PATH, or Windows Kits 10 x64 bin directories
- [sign.ps1:Invoke-SignTool] Executes signtool.exe with arguments and throws on non-zero exit code
- [check-install-policy.ps1:MsiPath] Mandatory string parameter specifying the compiled MSI path to validate
- [check-install-policy.ps1:Read-Rows] Executes a Windows Installer SQL view query and yields row string arrays while releasing COM records
- [check-install-policy.ps1:Set-SessionProperty] Sets a Windows Installer session property via COM late binding
- [check-install-policy.ps1:Get-SessionProperty] Reads a Windows Installer session property via COM late binding
- [check-install-policy.ps1:Get-PackageTemplate] Reads SummaryInformation property 7 (platform template string) from the MSI database
- [check-install-policy.ps1:Test-ControlVisible] Evaluates a compiled WiX control's visibility from Attributes and ControlCondition rows
- [install-policy.json:mode] Policy JSON declaring 'dualScope' mode, upgradeCode, payloads, wxs/wxl sources, and expected registry rows
- [install-policy.wxi:CraftScopeDlg] WiX include defining `INSTALLFOLDER`, `CRAFT_SCOPE` (`user`/`machine`), `HKCU`/`HKLM` `RegistrySearch` folder restoration, `CraftScopeDlg` scope picker, cross-context `<Launch>` conditions, and `<InstallUISequence>` ordering
- [vectorcraft.en-us.wxl:WixLocalization] en-US WiX localization overrides embedding `[ProductName]` and `[VectorcraftVersion]` into `WelcomeDlg*`, `VerifyReadyDlgInstallTitle`, `ShortcutsDlg*`, and `ExitDialogTitle`
- [portable.txt:VectorCraft portable mode] Marker file packaged in `-portable.zip` beside `vectorcraft.exe` selecting the sibling `VectorCraftData` settings/recovery/log folder over `%APPDATA%\VectorCraft`
- [INSTALLATION.md:Windows installation policy checks] Documentation describing Windows installer scope/upgrade policy and repeatable `test-install-policy.ps1` WiX metadata verification
- [vectorcraft.wxs:Package] WiX v4/v5 Package definition for VectorCraft (Scope='perUserOrMachine', MajorUpgrade AllowSameVersionUpgrades='yes')
- [vectorcraft.wxs:INSTALLDESKTOPSHORTCUT] Secure MSI property (default '1') controlling desktop shortcut installation
- [vectorcraft.wxs:ShortcutsDlg] Custom WiX UI dialog between InstallDirDlg and VerifyReadyDlg (skipping the license page)
- [vectorcraft.wxs:LaunchVectorcraft] Impersonated WixShellExec custom action launching VectorcraftExe unelevated on wizard finish
- [vectorcraft.wxs:VectorcraftFiles] ComponentGroup installing vectorcraft.exe, vectorcraft-cli.exe, Start Menu shortcut, and HKMU registry entries
- [vectorcraft.wxs:PdfDocumentation] ComponentGroup installing documentation files from DocsDir into INSTALLFOLDER
- [vectorcraft.wxs:DesktopShortcut] Conditional Component creating the Desktop shortcut and HKMU DesktopShortcut registry keypath

## Invariants
- [package.ps1:Get-PeHeader] Requires vectorcraft.exe to have Subsystem 2 (GUI) and vectorcraft-cli.exe to have Subsystem 3 (console), with COFF Machine matching Arch (0x8664, 0x14C, or 0xAA64), and requires `ProductName == 'VectorCraft'` (rejecting `'VectorCraft Nightly'` or missing VERSIONINFO)
- [nightly.ps1:Assert-NightlySource] Requires Windows `x64` (`x86_64-pc-windows-msvc`), explicit `VECTORCRAFT_VERSION`, `-BuildOnly` without `-SkipBuild`, clean `git status` matching `VECTORCRAFT_BUILD_SHA`/`VECTORCRAFT_BUILD_DATE`, `sign.ps1 -CheckBuildEnvironment` (no signing keys), PE `ProductName == 'VectorCraft Nightly'`, and excludes `vectorcraft-cli.exe` and `portable.txt` from the unsigned zip
- [package.ps1:Arch] Strips pre-release suffixes from Cargo.toml version for numeric MSI ProductVersion and halts on any native command failure ($ErrorActionPreference = 'Stop')
- [package.ps1:New-InstallerArt] Produces strictly 24-bit RGB BMP files at 493x58 and 493x312 pixels for WiX UI bitmaps
- [sign.ps1:Files] Throws when `-Required` is set without `WINDOWS_CERTIFICATE` or all six `AZURE_*` variables (and validates `Assert-AuthenticodeSignature` after signing); without `-Required` and without credentials, exits 0 leaving files unsigned—emitting a notice (`Write-Note` / `::notice::`) when `CRAFT_ALLOW_UNSIGNED=1` or a warning (`Write-Warn`) when unset, while throwing on any other non-empty `CRAFT_ALLOW_UNSIGNED`; verifies Microsoft.Trusted.Signing.Client 1.0.95 NuGet download against pinned SHA-256 hash 3bfcf1e0a3cb42af1692f0a8ed45c15de070c2de86f28a59b2795d904d8a920f
- [sign.ps1:Invoke-SignTool] Throws on any signtool sign or verify (/pa /v) non-zero exit code
- [check-install-policy.ps1:MsiPath] Validates the MSI only via a safe Windows Installer session (OpenPackage option 1) and read-only DB (OpenDatabase 0), refusing to execute any saved-option custom action whose Type is not 51 and releasing COM objects in finally blocks
- [check-install-policy.ps1:MsiPath] Enforces SecureCustomProperties containing INSTALLFOLDER, UpgradeCode matching install-policy.json, ALLUSERS='2'/MSIINSTALLPERUSER='1' defaults in dualScope mode, native ProgramFiles redirection, duplicate-install LaunchConditions, strict InstallUISequence/InstallExecuteSequence ordering (no CraftDefault* in execute sequence), resolver chain ordering, UI shield button parity with *User counterparts, and context-sensitive (Root='-1') Registry entries
- [vectorcraft.wxs:INSTALLDESKTOPSHORTCUT] Marked Secure='yes' so the checkbox choice persists across UAC elevation
- [vectorcraft.wxs:LaunchVectorcraft] Sets Impersonate='yes' so the application launches under the user's unelevated token

## Side Effects
- [package.ps1:Arch] Mutates process env vars (CARGO_TARGET_<TRIPLE>_RUSTFLAGS, VECTORCRAFT_REQUIRE_WINRES, VECTORCRAFT_BUILD_SHA, VECTORCRAFT_BUILD_DATE), reads Cargo.toml/assets/docs/CRAFT_FONTS_DIR, writes staged artifacts and BMPs, deletes .wixpdb files, and produces .msi and -portable.zip files in DIST
- [package.ps1:Invoke-Native] Spawns external processes: git, cargo build, wix build, sign.ps1, check-install-policy.ps1, and vectorcraft-cli.exe --version (when host architecture can execute target)
- [nightly.ps1:Copy-NightlyNotices] Runs `git rev-parse HEAD` / `git status --porcelain`, builds `vectorcraft` with `VECTORCRAFT_BUILD_CHANNEL=nightly-v1`, executes `vectorcraft.exe --version`, stages notices/OFL files, and writes `*.unsigned.zip` via `Compress-Archive`
- [sign.ps1:Files] Reads signing env vars, creates and removes a temporary directory in GetTempPath(), writes decoded cert.pfx or metadata.json, downloads Microsoft.Trusted.Signing.Client from api.nuget.org over HTTPS when using Azure Trusted Signing, and runs signtool.exe to sign (contacting timestamp server) and verify target binaries/MSIs
- [check-install-policy.ps1:MsiPath] Reads install-policy.json, opens the target MSI via WindowsInstaller.Installer COM object, reads Windows ProgramFiles/LOCALAPPDATA env vars, and writes test pass output to stdout
- [vectorcraft.wxs:VectorcraftApp] Writes HKMU registry entries under App Paths\vectorcraft.exe and Software\VectorCraft\InstallDir, installs executables/docs, and creates Start Menu and optional Desktop shortcuts during MSI installation

## Verification
- Run: `pwsh -File packaging/windows/test-install-policy.ps1`
