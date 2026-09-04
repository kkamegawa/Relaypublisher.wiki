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

### Supported operation types

`v1.1.0` supports `exists` and `version` only. Graph also defines `modifiedDate`, `createdDate`, and `sizeInMB`; each needs its own comparison-value format rule and its own tests, so they are deferred to a follow-up issue rather than shipped unvalidated.

| `OperationType` | `Operator` | `ComparisonValue` |
| --- | --- | --- |
| `exists` | must be omitted | must be omitted |
| `version` | required, one of the six comparison operators | required, one to four numeric parts of one to five digits each (`^\d{1,5}(\.\d{1,5}){0,3}$`) |

`notConfigured` is a legal Graph value for both `operationType` and `operator`, but it is the Graph-side "unset" sentinel: a manifest that spells it produces a rule that never matches on the device, which surfaces as an app that reinstalls on every sync. It is therefore rejected as manifest input, and the mapper synthesizes `operator: notConfigured` for `exists` instead.

Allowed `Operator` values: `equal`, `notEqual`, `greaterThan`, `greaterThanOrEqual`, `lessThan`, `lessThanOrEqual`. Matching is case-sensitive, consistent with every other manifest enum.

### Path and name rules

`Path` and `FileOrFolderName` are required, and they describe the **target device**, never the repository.

- `Path` accepts a drive-rooted path (`C:\Program Files\Contoso`), a root-relative path (`\Program Files\Contoso`), a UNC path (`\\server\share\Contoso`), or an environment-variable-rooted path (`%ProgramFiles%\Contoso`). Intune expands the environment variable on the device, in the 32-bit context when `Check32BitOn64System` is true.
- `FileOrFolderName` is a single leaf name: no directory separators. Move any directory part into `Path`.
- Wildcards (`*`, `?`) are rejected in both. Intune does not expand them, so a wildcard silently never matches.
- Both are rejected if they contain `<`, `>`, `"`, `|`, or control characters, or if they have leading/trailing whitespace.

`Path` must never be passed through `PathSafety`. `PathSafety.ResolveWithin` joins against the repository root and `IsSafeRelativePath` rejects rooted paths, so applying it would reject every legal value above and would be semantically wrong. The plausibility helpers therefore live in `ManifestValues`, not `PathSafety`, to keep that boundary obvious.

Script-only and file-only properties are mutually exclusive in both directions. macOS detection behavior is unchanged, and file-only properties are rejected for `Platform: macos`.

## Design and implementation

1. Update the canonical overview and schema (`doc/00-overview.md`, `doc/01-manifest-schema.md`, `doc/02-dotnet-architecture.md`) before changing implementation code.
2. Model Windows detection as type-safe script and file variants while keeping current script manifests compatible. Every new `DetectionManifest` property is nullable; see item 8.
3. Validate the discriminator, required properties, the allowed operation/operator subsets, the operation/operator/comparison-value combinations, the comparison-value format per operation, the target-device path and name rules, and mutually exclusive fields.
4. Read `Detection.ScriptFile` only for `Type: script`. `WindowsAppPublisher.ReadDetectionScriptAsync` currently dereferences `Detection!.ScriptFile!` unconditionally and feeds it to `PathSafety.ResolveWithin`, so it must branch on the detection type and return null for `Type: file` - the skip is driven by the type, not by tolerating a missing path. `WindowsStagingService` and `PlanService.EnumerateReferencedFiles` already guard with `Detection?.ScriptFile is { }` and need no change.
5. Change `Win32LobAppPayloadMapper.Map`'s `detectionScriptContent` parameter to `string?` and dispatch on the validated `Detection.Type`. The default arm throws, so adding a detection type without a mapping arm can never silently emit a PowerShell rule. This path is reached by `EnsureMappableAsync`, `CreateAppAsync`, and `UpdateAppAsync`, and `--dry-run` also calls `EnsureMappableAsync`, so a dry run exercises the full mapping fail-closed.
6. Map file detection to `#microsoft.graph.win32LobAppFileSystemRule`, including `ruleType` fixed to `detection`, plus `path`, `fileOrFolderName`, `check32BitOn64System`, `operationType`, `operator`, and `comparisonValue`.
7. Make the `rules` payload polymorphic. `Win32LobAppPayload.Rules` is a `List<Win32LobAppDetectionRulePayload>` today, and System.Text.Json serializes by declared type, so a base-typed list silently drops derived properties. Introduce an abstract `Win32LobAppRulePayload` carrying `ruleType`, annotate it with `[JsonPolymorphic(TypeDiscriminatorPropertyName = "@odata.type")]` plus a `[JsonDerivedType]` per rule, remove the hand-written `@odata.type` properties from the derived types (a property colliding with the discriminator throws at the first Graph call, not at build time), rename `Win32LobAppDetectionRulePayload` to `Win32LobAppPowerShellScriptRulePayload`, and change the element type of `Rules`. The discriminator is emitted first, so the existing script rule's wire format is unchanged. Test JSON fixtures must put `@odata.type` first.
8. Keep the deterministic input hash stable. `InputHashCalculator` drops nulls, so every new property must be nullable - notably `bool? Check32BitOn64System` - or every existing manifest's hash changes and every app is republished. Pin this with a test. Note the intended asymmetry: for `file` detection the criteria are manifest fields, so editing them changes the hash and republishes; for `script` detection the script body is still excluded from the hash (`doc/00-overview.md` 6.7).
9. Preserve script mapping to `#microsoft.graph.win32LobAppPowerShellScriptRule` and preserve create/update behavior.
10. Add focused tests for both variants and invalid mixed inputs; see the verification section.
11. Update user documentation, samples, and repository records:
    - Canonical, Japanese-only: `doc/00-overview.md`, `doc/01-manifest-schema.md` (the Windows examples and the Windows Graph mapping table), `doc/02-dotnet-architecture.md` (the `DetectionManifest` declaration).
    - English/Japanese pairs: `README.md` / `README_ja.md`, `doc/05-operation.md` / `_ja`, `doc/06-troubleshooting.md` / `_ja`, `doc/07-local-e2e.md` / `_ja`, `samples/manifests/README.md` / `README_ja.md`.
    - Samples: no Windows `Type: file` sample exists. Add one and update the catalog table in both languages.
    - Records: update the affected design decision in `doc/00-overview.md` first, then record the decision in `doc/adr.md` and the session outcome in `doc/task.md`.
12. Build, test, pack, and inspect the package. Release the additive feature as `v1.1.0` through the existing draft-release and Trusted Publishing workflow after the exact artifacts are reviewed.

## Release boundary

This plan is complete for Relaypublisher when `v1.1.0` has reached all three package destinations. Updating the `intuneapps` consumer manifests and running their dry-run is follow-up work in a separate repository, tracked below.

## Consumer verification (separate repository)

After the new `relaypublisher` version is available, update only these `intuneapps` manifests:

- `Global-Secure-Access-arm64.yaml`
- `Global-Secure-Access-x64.yaml`

Use the documented Global Secure Access executable path and a `greaterThanOrEqual` version comparison for `2.32.294`. Preserve assignments and architecture-specific installers. Run `plan`, `validate`, `package`, and `publish --dry-run` for both manifests and verify that no Intune write occurred.

Production Intune publishing is outside this plan and requires separate approval.

## Verification

- Parse the changed YAML and JSON artifacts.
- Run `dotnet build --configuration Release` and the complete Release test suite.
- Run targeted positive and negative tests for file and script detection:
  - Serialization: the file rule emits `@odata.type` as the rule object's first property with value `#microsoft.graph.win32LobAppFileSystemRule`; the script rule's wire format is unchanged; a `rules` list holding both kinds emits each with its own discriminator (the declared-type regression).
  - Mapper: `exists` produces `operator: notConfigured` with a null `comparisonValue`; `version` copies operator and value verbatim; an omitted `Check32BitOn64System` maps to false; `Type: file` maps with a null script content; `Type: script` with null content throws; an unmapped `Detection.Type` throws.
  - Publisher: `EnsureMappableAsync` succeeds for `Type: file` against a repository root containing no files, proving no disk access; `Type: script` with a missing script still throws `ManifestLoadException`.
  - Validation: valid `exists` and `version` manifests; `notConfigured` rejected for both enums; `exists` with `Operator` or `ComparisonValue` rejected; `version` with a missing or non-numeric `ComparisonValue` rejected; relative, unterminated-`%`, and wildcard `Path` rejected while drive-rooted, UNC, and `%ProgramFiles%` forms are accepted; `FileOrFolderName` with a separator or wildcard rejected; script-only and file-only fields rejected in both directions; macOS unaffected; the unsupported-type message lists `script, file`.
  - Hash, staging, and plan: an unchanged script-detection manifest hashes identically before and after the model change; two file-detection manifests differing only in `ComparisonValue` hash differently; a `Type: file` app stages without a `ScriptFile`.
- Run `dotnet list package --vulnerable --include-transitive` and inspect the packed `.nupkg` and `.snupkg` contents.
- Run `git diff --check` and verify English/Japanese documentation parity.
- Verify the GitHub draft release provenance and all three package destinations before consuming `v1.1.0`.
- Confirm the two consumer dry-run results report zero published applications. Note that `publish --dry-run` does not print the detection rule, so the mapped rule contents are covered by the unit tests and by `EnsureMappableAsync` failing closed, not by reading dry-run output.

## Out of scope

- `modifiedDate`, `createdDate`, and `sizeInMB` operation types.
- Registry and MSI product-code detection.
- Requirement rules; only detection rules are generated.
- Printing the detection rule in `plan` or `publish --dry-run` output.
- Publishing Global Secure Access to production Intune.
