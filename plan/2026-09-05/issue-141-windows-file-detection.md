# Issue #141: Windows file-system detection rules

[日本語](issue-141-windows-file-detection_ja)

## Tracking

- Parent: [Issue #141](https://github.com/kkamegawa/Relaypublisher/issues/141)
- Manifest model and validation: [Issue #142](https://github.com/kkamegawa/Relaypublisher/issues/142)
- Microsoft Graph mapping: [Issue #143](https://github.com/kkamegawa/Relaypublisher/issues/143)
- Documentation, validation, and release: [Issue #144](https://github.com/kkamegawa/Relaypublisher/issues/144)
- Branch: `feature/141-windows-file-detection`
- Pull request title: `add: support Windows file-system detection rules`

## Goal

Add first-class, scriptless Windows Win32 application detection based on the Microsoft Graph `win32LobAppFileSystemRule` contract. Existing PowerShell-script detection remains supported without a manifest migration.

The first consumer is the pair of Global Secure Access 2.32.294 manifests in the `intuneapps` repository. They will detect `GlobalSecureAccessClient.exe` by file version without adding or staging a detection script.

## Manifest contract

`Detection.Type` is a discriminator with `script` and `file` values.

For `script`, `ScriptFile`, `RunAs32Bit`, and `EnforceSignatureCheck` retain their current behavior. File-only properties are rejected.

For `file`, the manifest uses:

```yaml
Detection:
  Type: file
  Path: 'C:\Program Files\Global Secure Access Client\TrayApp'
  FileOrFolderName: GlobalSecureAccessClient.exe
  OperationType: version
  Operator: greaterThanOrEqual
  ComparisonValue: "2.32.294"
  Check32BitOn64System: false
```

`Path` and `FileOrFolderName` are required nonblank target-device values. `OperationType` and `Operator` accept only Microsoft Graph v1.0 values. Comparison-based operations require `ComparisonValue`; the `exists` operation does not accept a comparison value and uses `notConfigured` as its operator. Script-only and file-only properties are mutually exclusive. macOS detection behavior is unchanged.

## Design and implementation

1. Update the canonical overview and schema before changing implementation code.
2. Model Windows detection as type-safe script and file variants while keeping current script manifests compatible.
3. Validate the discriminator, required properties, allowed Graph v1.0 enum values, operation/operator/value combinations, and mutually exclusive fields.
4. Stage and hash `ScriptFile` only for script detection. A target-device file-system path must never be resolved as a repository path.
5. Map file detection to `#microsoft.graph.win32LobAppFileSystemRule`, including `path`, `fileOrFolderName`, `check32BitOn64System`, `operationType`, `operator`, and `comparisonValue`.
6. Preserve script mapping to `#microsoft.graph.win32LobAppPowerShellScriptRule` and preserve create/update behavior.
7. Add focused manifest, validation, planning, staging, hashing, serialization, create, and update tests for both variants and invalid mixed inputs.
8. Update English and Japanese user documentation and examples.
9. Build, test, pack, and inspect the package. Release the additive feature as `v1.1.0` through the existing draft-release and Trusted Publishing workflow after the exact artifacts are reviewed.

## Consumer verification

After the new `relaypublisher` version is available, update only these `intuneapps` manifests:

- `Global-Secure-Access-arm64.yaml`
- `Global-Secure-Access-x64.yaml`

Use the documented Global Secure Access executable path and a `greaterThanOrEqual` version comparison for `2.32.294`. Preserve assignments and architecture-specific installers. Run `plan`, `validate`, `package`, and `publish --dry-run` for both manifests and verify that no Intune write occurred.

Production Intune publishing is outside this plan and requires separate approval.

## Verification

- Parse the changed YAML and JSON artifacts.
- Run `dotnet build --configuration Release` and the complete Release test suite.
- Run targeted positive and negative tests for file and script detection.
- Run `dotnet list package --vulnerable --include-transitive` and inspect the packed `.nupkg` and `.snupkg` contents.
- Run `git diff --check` and verify English/Japanese documentation parity.
- Verify the GitHub draft release provenance and all three package destinations before consuming `v1.1.0`.
- Confirm the two consumer dry-run results report zero published applications.
