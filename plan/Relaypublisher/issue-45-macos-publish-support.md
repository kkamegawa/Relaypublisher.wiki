# Issue #45: publish — macOS support (with sub-issues #54 / #63 / #65)

## Context

`doc/00-overview.md` §6.13 and `doc/02-dotnet-architecture.md` Phase 8 already design macOS distribution (`macOSPkgApp` / `macOSLobApp`), but it is unimplemented. `PublishOrchestrator` currently skips every non-Windows platform with a warning — a defensive skip explicitly called out in the #34 PR review as a placeholder "until a macOS publish flow exists."

Investigation showed #45 cannot be built as a standalone change:

- `ManifestValues.Platforms` is `["windows"]` only, so `Platform: macos` fails validation.
- `DetectionManifest` has no `IncludedApps` field, macOS's only detection mechanism.
- `AppManifest.Source` (the macOS single-source item) has model support but no staging path, so `package` never produces macOS artifacts.
- macOS has no IntuneWinAppUtil equivalent — the `.pkg` must be encrypted in-process to be uploadable as a `mobileAppContentFile`.

Per the user's decision, #54 (manifest/validation/staging foundation), #63 (icon validation), and #65 (docs alignment) are linked as sub-issues of #45 and implemented together. Content upload (including encryption) is in scope.

**Outcome**: `validate` → `plan` → `package` → `publish` works end-to-end for macOS PKG apps, reaching `publishingState: published` in Intune with assignments applied.

## Pre-work (GitHub)

1. Link sub-issues (`gh` CLI fails with a TLS error in this sandbox; use `curl` with `gh auth token` instead):
   ```bash
   for id in 5035484724 5035488642 5035488816; do curl -sS -X POST -H "Authorization: Bearer $(gh auth token)" -H "Accept: application/vnd.github+json" https://api.github.com/repos/kkamegawa/Relaypublisher/issues/45/sub_issues -d "{\"sub_issue_id\": $id}"; done
   ```
   (#54=5035484724, #63=5035488642, #65=5035488816)
2. Register this plan to the GitHub Wiki in English before implementation starts (per repository convention: wiki root page `plan` → per-repository sub-page → this plan's markdown, one page per plan). No URLs, IP addresses, emails, or GUIDs from this plan are copied into the wiki page verbatim beyond the public Microsoft Learn documentation links already cited here.
3. Implement as a **stack of 4 branches/PRs**, one per sub-issue, using the `gh-stack` skill, in dependency order:
   - `feature/54-macos-manifest-foundation` (base: `main`)
   - `feature/63-icon-validation` (base: #54's branch)
   - `feature/45-macos-publish-support` (base: #63's branch)
   - `docs/65-macos-docs-alignment` (base: #45's branch)

   Each branch gets its own PR (stacked, via `gh-stack`), each PR closes its own issue, and each is reviewable independently. Commit messages are English (`add:` / `fix:` / `update:` / `remove:`), one or more commits per branch as needed — consistent with the stacked-PR history from #36–#38.

## Confirmed Graph facts (verified against Microsoft Learn)

| Item | Fact | Impact |
|---|---|---|
| `macOSPkgApp` | **beta-only** (does not exist in v1.0) | pkg create/update/list use absolute `/beta/` paths |
| `macOSLobApp` | exists in v1.0 | lob stays on `/v1.0/` |
| pkg detection | `includedApps` (`macOSIncludedApp`: `bundleId` + `bundleVersion`) | maps directly from manifest `Detection.IncludedApps` |
| lob detection | `childApps` (`macOSLobChildApp`: `bundleId` + `buildNumber` + `versionNumber`) | **different property names than pkg** — same manifest input maps to a different shape |
| `minimumSupportedOperatingSystem` | `macOSMinimumOperatingSystem` = a set of booleans, exactly one true | needs a version → flag-name table |
| Flag version coverage | v1.0 has `v10_13` through `v13_0`. `v14_0` / `v15_0` / `v26_0` are **beta-only** | lob (v1.0) must explicitly fail when macOS 14+ is requested |
| Other pkg-only fields | `primaryBundleId` / `primaryBundleVersion` / `ignoreVersionDetection` / `preInstallScript` / `postInstallScript` | use the first three; scripts are out of scope |
| Content | `POST /deviceAppManagement/mobileApps/{id}/contentVersions` works with or without an `@odata.type` cast | macOS requests use the `microsoft.graph.macOSPkgApp` / `macOSLobApp` cast; Windows paths are unchanged |

## Phase 1 — #54: manifest model / validation / staging foundation

### Model (`src/IntuneLobPublisher.Core/Manifests/`)

- Add `IncludedApps: List<IncludedAppManifest>?` and `IgnoreAppVersion: bool?` to `src/IntuneLobPublisher.Core/Manifests/DetectionManifest.cs`. New `IncludedAppManifest { BundleId, BundleVersion }` in the same file, matching the sample manifest and `doc/01-manifest-schema.md` §5.3 key names.
- `AppManifest.AppType` / `.Source` already exist — no change needed.

### Allowed values (`Validation/ManifestValues.cs`)

- `Platforms = ["windows", "macos"]`
- `MacOsInstallerTypes = ["pkg"]`, `MacOsAppTypes = ["pkg", "lob"]`, `DefaultMacOsAppType = "pkg"`

### Validation (`Validation/ManifestValidator.cs`)

Restructure `AppManifestValidator` with platform-conditional rules. Existing Windows rules get `.When(a => a.Platform == "windows")` guards and keep current behavior unchanged.

- `InstallerType`: windows → `win32`, macos → `pkg`
- `AppType`: allowed for macos only (`MacOsAppTypes`); fail if set on windows
- `Package`: required on windows / forbidden on macos. `Source`: required on macos (reuse `SourceManifestValidator`) / forbidden on windows
- `Install`: required on windows / forbidden on macos (a PKG has no install command line)
- `Detection`: windows keeps the existing script rule. macos requires `IncludedApps` to have at least one entry, each with non-empty `BundleId` / `BundleVersion`; `Type` / `ScriptFile` are forbidden
- `Requirements.MinimumOSVersion` required for both platforms (existing). `Requirements.Architecture`'s existing conditional rule already accommodates the macOS sample (which omits it)
- Keep the existing `IsMacOsPkg` rule rejecting `Intent: uninstall`
- Add to `IntunePackageManifestValidator`: if any app has `AppType: lob`, the top-level `Icon` is required (`doc/01-manifest-schema.md` §5.4)

### Staging

- New `Staging/MacOsStagingService.cs` (`IMacOsStagingService`), mirroring `src/IntuneLobPublisher.Core/Staging/WindowsStagingService.cs`: validate every path with `PathSafety`, download the single `Source` item via the existing `SourceProviderRegistry`, verify SHA256 with `ChecksumVerifier`, write `staging-summary.json`. `StagingOptions` / `StagingResult` are shared.
- `InputHashCalculator.ComputeInputHashAsync(manifest, stagingDirectory, ct)` is already platform-agnostic (it walks the staging directory) and needs no change.

### Package artifact metadata

`src/IntuneLobPublisher.Core/Packaging/PackageMetadata.cs` requires `IntuneWinFile` / `IntuneWinSha256`, which don't fit macOS.

- Add `ContentFile` / `ContentSha256`, make `IntuneWinFile` / `IntuneWinSha256` nullable
- Windows writer keeps writing both (so existing `package-metadata.json` readers keep working); macOS writes only `ContentFile` / `ContentSha256`
- `src/IntuneLobPublisher.Core/Packaging/PackageMetadataReader.cs` resolves `ContentFile ?? IntuneWinFile`, throwing `PackagingException` if both are null. Rename `PackageArtifacts.IntuneWinPath` → `ContentPath` (and follow through `IntuneWinPackageResult` / `PublishOrchestrator.ToPackageResult`)

### CLI

- `src/IntuneLobPublisher.Cli/Commands/PackageCommand.cs`: pick the staging service per app entry by platform. The "`.intunewin` generation requires Windows" guard only fires when a Windows entry is present, so a macOS-only manifest still packages on Linux/macOS runners.

### Tests

`ManifestValidationTests`: macOS accept/reject cases (default `AppType: pkg`, empty `IncludedApps`, Windows fields present on a macOS entry, `lob` without `Icon`). New `MacOsStagingServiceTests` mirroring the fake-source-provider setup in `WindowsStagingServiceTests`.

## Phase 2 — #63: icon existence, format, and size validation

- Add `IconExtensions = [".png", ".jpg", ".jpeg"]` and `MaxIconBytes` (1 MiB, documented as an operational limit) to `ManifestValues`
- Add the extension rule to `ManifestValidator` (pure, no I/O)
- New `Validation/ManifestAssetValidator.cs`: takes the repo root, checks `Icon` exists, is not a directory, and is under the size limit, returning error strings. Add a `repoRoot` parameter to `src/IntuneLobPublisher.Cli/Commands/CommandSupport.cs:65` and call it there (all three callers — validate/package/publish — already have `repoRoot`)
- Keep the existing `UnsupportedIconFormatException` (`src/IntuneLobPublisher.Core/Publishing/Win32LobAppPayloadMapper.cs:94`) as defense in depth
- Document icon constraints (format, size, lob requirement) in `doc/01-manifest-schema.md`
- Tests: extension cases in `ManifestValidationTests`; new `ManifestAssetValidatorTests` for existence/size cases

## Phase 3 — #45: macOS publish implementation

All under `src/IntuneLobPublisher.Core/Publishing/`.

### 1. Payload models: `MacOsAppPayload.cs`

`MacOsPkgAppPayload` (`#microsoft.graph.macOSPkgApp`) and `MacOsLobAppPayload` (`#microsoft.graph.macOSLobApp`). Shared fields (displayName / description / publisher / owner / developer / informationUrl / largeIcon / roleScopeTagIds / notes / fileName / minimumSupportedOperatingSystem / ignoreVersionDetection) live in a base class. Follow `src/IntuneLobPublisher.Core/Publishing/Win32LobAppPayload.cs`'s `[JsonPropertyName]` + `JsonIgnoreCondition.WhenWritingNull` conventions and its create-only `notes` handling. Reuse `MimeContentPayload` for `largeIcon`.

### 2. `MacOsMinimumOperatingSystemTable.cs`

Same shape as `src/IntuneLobPublisher.Core/Publishing/WindowsReleaseTable.cs`: maps `"14.0"` / `"13"` / `"10.15"` etc. to the corresponding flag name. Unknown versions throw a new `UnsupportedMacOsVersionException`. When `AppType: lob` (v1.0) requests macOS 14+, fail with a message pointing at `AppType: pkg`.

### 3. `MacOsAppPayloadMapper.cs`

Pure mapping (no I/O). Maps `Detection.IncludedApps` to `includedApps` for pkg, `childApps` for lob. pkg's `primaryBundleId` / `primaryBundleVersion` come from the first `IncludedApps` entry (`doc/01-manifest-schema.md` §5.4: "the first entry is used for report display"). `ignoreVersionDetection` ← `Detection.IgnoreAppVersion`. `fileName` ← `Source.Destination`. lob's `versionNumber` / `buildNumber` also come from the first `IncludedApps` entry's `BundleVersion`.

### 4. `GraphMacOsAppClient.cs`

`IMacOsAppClient { CreateAppAsync, UpdateAppAsync }`. pkg uses `/beta/deviceAppManagement/mobileApps`, lob uses `/v1.0/...`, following the same absolute-path base-segment-replacement technique already used by `src/IntuneLobPublisher.Core/Publishing/Assignments/AssignmentGraphClient.cs:334`. Error handling mirrors `src/IntuneLobPublisher.Core/Publishing/GraphWin32LobAppClient.cs`.

### 5. `PkgContentPreparer.cs` — .pkg encryption

Win32 gets an already-encrypted `.intunewin` from IntuneWinAppUtil; macOS has no equivalent tool, so this encrypts in-process. `src/IntuneLobPublisher.Core/Publishing/IntuneWinContentExtractor.cs` already *reads* this Intune scheme — this *writes* it:

- AES-256-CBC / PKCS7, random 32-byte key + 16-byte IV
- Encrypted file layout: `HMACSHA256(macKey, IV ‖ ciphertext)` (32 bytes) ‖ `IV` (16 bytes) ‖ `ciphertext`
- `fileDigest` = SHA256 of the plaintext `.pkg`, `fileDigestAlgorithm` = `"SHA256"`, `profileIdentifier` = `"ProfileVersion1"`
- Writes to a temp file, deleted on `Dispose`

> Note: this format has no public Microsoft specification and, like `IntuneWinContentExtractor`, relies on the community-established scheme. Real-tenant verification (see Verification below) is required.

### 6. Platform-neutral content upload

- Extract `IUploadableContent : IDisposable` (`ContentFileName` / `EncryptionInfo` / `UnencryptedContentSize` / `EncryptedContentSize` / `OpenEncryptedContentStream()`), implemented by both the existing `IntuneWinContent` and a new `PkgContent`
- Rename `src/IntuneLobPublisher.Core/Publishing/Win32LobAppContentUploadOrchestrator.cs` to `MobileAppContentUploadOrchestrator`, changing its dependency from the `.intunewin` extractor to `IUploadableContent`. Polling, SAS renewal, commit, activation, and notes-refresh logic are unchanged
- Let `src/IntuneLobPublisher.Core/Publishing/GraphMobileAppContentClient.cs`'s path building take a `(string? ODataCast, bool UseBeta)` context. Windows passes `(null, false)` — **paths unchanged** — macOS passes `("microsoft.graph.macOSPkgApp", true)` / `("microsoft.graph.macOSLobApp", false)`

### 7. `IPlatformAppPublisher` strategy

`src/IntuneLobPublisher.Core/Publishing/PublishOrchestrator.cs`'s shared flow (resolve → version guard → read package metadata → build management metadata → content upload → assignment plan/apply) stays; platform-specific parts move behind:

```
IPlatformAppPublisher
  Task<string> CreateAsync(PublishRequest request, string notes, CancellationToken ct)
  Task UpdateAsync(string appId, PublishRequest request, CancellationToken ct)
  Task ValidateMappingAsync(PublishRequest request, CancellationToken ct)   // surfaces mapping errors in dry-run too
  Task<IUploadableContent> PrepareContentAsync(string contentPath, CancellationToken ct)
  MobileAppContentTarget ContentTarget { get; }
```

- `WindowsAppPublisher`: detection-script + icon reading, `Win32LobAppPayloadMapper`, `IWin32LobAppClient`, `IIntuneWinContentExtractor` (moves the current `ReadDetectionScriptAsync` / `ReadIconAsync` here)
- `MacOsAppPublisher`: icon reading, `MacOsAppPayloadMapper`, `IMacOsAppClient`, `IPkgContentPreparer`
- `PublishOrchestrator` dispatches on `app.Platform`; an unmatched platform still returns `SkippedPlatformNotSupported` (kept for future platforms). Rewrite the comment at `src/IntuneLobPublisher.Core/Publishing/PublishOrchestrator.cs:70` ("only windows is supported") to reflect the new reality

### 8. App-resolution API version

`src/IntuneLobPublisher.Core/Publishing/GraphIntuneAppDirectory.cs:15` lists v1.0 `mobileApps`. Since `macOSPkgApp` is beta-only, it may not appear in the v1.0 listing — switch listing to `/beta/deviceAppManagement/mobileApps?$select=id,displayName,notes` (`id`/`displayName`/`notes` are identical across versions). This can affect Windows app resolution too, so a test confirms existing Windows behavior is unchanged.

### 9. DI wiring

`src/IntuneLobPublisher.Cli/Commands/PublishComposition.cs` builds both publishers and passes them to `PublishOrchestrator`. Update its class comment (currently "v1.0 base address") to describe the v1.0/beta split.

### Tests (`tests/IntuneLobPublisher.Core.Tests/Publishing/`)

- `MacOsAppPayloadMapperTests` — pkg/lob payload shapes, `includedApps` vs `childApps`, `primaryBundle*`, largeIcon, create-only notes
- `MacOsMinimumOperatingSystemTableTests` — known/unknown versions, lob v14+ failure
- `GraphMacOsAppClientTests` — pkg hits `/beta/`, lob hits `/v1.0/`, `client-request-id` propagation on error (reuse the stub-handler pattern from `GraphWin32LobAppClientTests`)
- `PkgContentPreparerTests` — decrypting with the generated key/IV recovers the original plaintext, HMAC verifies, digest matches plaintext SHA256, `EncryptedContentSize` matches the actual size
- `PublishOrchestratorTests` — macOS create → content upload → assignment path, dry-run, content-upload skip on matching inputHash, unsupported-platform skip preserved
- `Win32LobAppContentUploadOrchestratorTests` — ported to confirm the Windows path still works after the rename

## Phase 4 — #65 + documentation alignment

#65 originally asked to "clarify the sample is schema-target only," but since macOS now actually works, it is reinterpreted as **"reflect that it is now implemented"** (recorded as a comment on #65 itself).

- `samples/manifests/contoso-tool-macos-arm64.yaml`: remove the "macOS support is not implemented" header note
- `README.md` / `README_ja.md`: add a supported-platforms section (Windows win32 / macOS pkg & lob, with their constraints)
- `doc/05-operation.md` / `_ja`: macOS operational notes — `AppType: pkg` uses Graph beta; `AppType: lob` requires Developer ID Installer signing, an 8 GB→2 GB limit, a mandatory Icon, and can only target macOS up to 13 for minimum OS; a macOS-only manifest doesn't need a Windows runner for `package`
- `doc/06-troubleshooting.md` / `_ja`: macOS-specific failures (unknown minimum-OS version, lob + macOS 14+, missing `IncludedApps`, PKG content commit failures)
- `doc/00-overview.md` §6.13: document that `macOSPkgApp` is beta-only and the resulting v1.0/beta split (this is the design source of truth, so it stays here)
- `doc/01-manifest-schema.md`: confirm icon constraints (Phase 2) and `IncludedApps` / `IgnoreAppVersion` documentation

## Verification

Sandbox constraint (from memory): never run `dotnet clean`. Build and test in one background Bash call:

```bash
dotnet build IntuneLobPublisher.slnx && dotnet exec tests/IntuneLobPublisher.Core.Tests/bin/Debug/net10.0/IntuneLobPublisher.Core.Tests.dll --no-ansi --no-progress
```

Check the `Test summary` output. Also exercise the CLI end-to-end where no Graph write is involved:

```bash
dotnet run --project src/IntuneLobPublisher.Cli -- validate --manifest samples/manifests/contoso-tool-macos-arm64.yaml
```

```bash
dotnet run --project src/IntuneLobPublisher.Cli -- package --manifest samples/manifests/contoso-tool-macos-arm64.yaml --output ./out --dry-run
```

**Real-tenant verification remains outstanding** (tracked separately by #48, "integration test project against a validation tenant"). In particular, `PkgContentPreparer`'s encryption format has no public specification and is community-derived, so someone must manually confirm a real Intune tenant reaches `commitFileSuccess` → `published` via `publish`. This will be called out explicitly in the PR description.
