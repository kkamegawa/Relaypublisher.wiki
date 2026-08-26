# Issue #112: macOS PKG detection primary bundle selection

[日本語](plan/Relaypublisher/issue-112-macos-primary-bundle-selection_ja)

## Tracking

- Parent issue: #112
- Repository design source: `doc/issues/issue-022-macos-primary-bundle-selection.md`, `doc/00-overview.md` §6.21, `doc/01-manifest-schema.md` §5.4.3

## Goal

A macOS PKG (`macOSPkgApp`/`macOSLobApp`) can bundle more than one app — for example, Microsoft Global
Secure Access for macOS bundles Microsoft AutoUpdate (MAU) inside the same `.pkg`. Intune uses the
**first** `IncludedApps` entry as the detection/report primary (`primaryBundleId`/`primaryBundleVersion`
for pkg, top-level `buildNumber`/`versionNumber` for lob), so a bundled updater listed first — or a
reordering during manifest edits — makes version detection run against the wrong app.

This phase is design-only: manifest schema, documentation, sample manifest, and this plan page. No
`src/` changes; implementation is tracked as a follow-up scoped from `doc/issues/issue-022-macos-primary-bundle-selection.md`.

## Manifest contract

Add an optional `Detection.PrimaryBundleId` (nullable `string?`) to select which `IncludedApps` entry is
primary, applicable to both `AppType: pkg` and `AppType: lob`.

```yaml
Detection:
  IgnoreAppVersion: true
  PrimaryBundleId: com.microsoft.globalsecureaccess
  IncludedApps:
    - BundleId: com.microsoft.globalsecureaccess.client
      BundleVersion: 1.2.3
```

| Manifest value | Behavior |
|---|---|
| Omitted | Unchanged: `IncludedApps[0]` is primary; `inputHash` unaffected |
| Set, exactly one match | The matching entry is primary; reordered to the front of the Graph payload |
| Set, zero or multiple matches | Validation error |

- Matching is exact **or** a segment-boundary prefix: `entry.BundleId == PrimaryBundleId` or
  `entry.BundleId` starts with `PrimaryBundleId + "."` (ordinal, case-sensitive). This prevents
  `com.microsoft.global` from spuriously matching `com.microsoft.globalsecureaccess.*`.
- `Platform: windows` with `PrimaryBundleId` set fails validation.
- Empty or whitespace-only values fail validation.
- `IgnoreAppVersion` is independent and composable: `PrimaryBundleId` picks *which* app is primary;
  `IgnoreAppVersion` picks whether its version participates in detection at all.
- **Excluding a bundled updater is done by omission**, not by an exclude-list field: do not list it in
  `IncludedApps`. This follows Microsoft's guidance for unmanaged PKG apps — `includedApps` should list
  only apps the PKG actually installs, and a listed-but-missing app blocks install-status reporting.
  There is no `ExcludeBundleIds` field and no built-in known-updater denylist (see Scope boundaries).

## Hash compatibility

Same contract as `Categories` (issue #99 / `doc/issues/issue-021-intune-app-categories.md`):

- `Detection.PrimaryBundleId` is `string?` with no default. Canonical manifest JSON omits null
  properties, so manifests that omit the field keep a byte-identical `manifestHash`/`inputHash`.
- Setting it changes `inputHash`, triggering repackage/re-upload (up to 8 GB for macOS PKG) — intended,
  since the operator is correcting a detection rule.
- `ManifestLoader` uses `IgnoreUnmatchedProperties()`; alternating an old CLI (which ignores the field)
  with a new one makes the hash oscillate. Align CI and local CLI versions once this field is adopted.
- `SchemaVersion` stays `"1.0"` (additive optional field).

## Pkg introspection (multi-bundle detection at download time)

The manifest alone cannot tell what a `.pkg` actually bundles. The design also calls for inspecting the
downloaded pkg during `package`/`publish` (and `validate` when the source is already local):

- Parse the pkg's xar table of contents — the `Distribution`/`PackageInfo` XML lists
  `<bundle id="..." CFBundleShortVersionString="...">` entries. No payload (cpio.gz) extraction and no
  `pkgutil` dependency; implementable with `System.IO.Compression` + `System.Xml` only, so it works on
  any CI OS.
- Cross-check the discovered bundle list against the manifest:

  | Condition | Result |
  |---|---|
  | Pkg has multiple bundles, `PrimaryBundleId` unset | Warning |
  | A manifest-listed/`PrimaryBundleId` bundle id is not found in the pkg | Warning |
  | `PrimaryBundleId` set and its match is found in the pkg | No warning |

- **Confirmation and `--force`**:

  | Execution context | Behavior |
  |---|---|
  | Interactive (TTY) | Show the warning, prompt to continue ([y/N]); declining exits non-zero |
  | `--force` passed | Skip the prompt, log the warning only — does not block CI |
  | Non-interactive, no `--force` | Fail safe, telling the user to pass `--force` |

- The current pipeline does not surface FluentValidation `Warning` severity to CLI output; propagating
  warnings, the confirmation prompt, and `--force` are all implementation-phase work.

## Documentation and sample

- `doc/00-overview.md` §6.21 (new) records the decision; §6.13 cross-references it.
- `AGENTS.md` invariant line updated to mention `Detection.PrimaryBundleId`.
- `doc/01-manifest-schema.md` §5.4.3 (new) documents the field, matching rule, validation table, pkg
  introspection behavior, and hash compatibility; §5.3 example and §5.7 mapping table updated.
- `samples/manifests/global-secure-access-macos-arm64.yaml` (reference-only, fictitious source) shows
  `PrimaryBundleId` with Microsoft AutoUpdate deliberately omitted from `IncludedApps`.
- `samples/manifests/README.md`/`README_ja.md` gain a table row and a "Primary bundle selection" section.

## Scope boundaries

- No built-in known-updater denylist (e.g. `com.microsoft.autoupdate*`) or automatic warning based on it.
- No automatic manifest generation from pkg-discovered bundles.
- No implicit filtering of `IncludedApps` — exclusion is always done by omission in the manifest.
- No reordering of the manifest file itself — reordering happens only in the generated Graph payload.
- No pkg payload (cpio.gz) extraction or on-disk file verification — only the declared TOC metadata is
  trusted.
- Implementation (`DetectionManifest.cs`, `ManifestValidator.cs`, `MacOsAppPayloadMapper.cs`, a new pkg
  TOC reader, CLI prompt/`--force`, and tests) is out of scope for this design phase.
