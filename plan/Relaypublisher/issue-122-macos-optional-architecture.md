# Issue #122: macOS optional Architecture (default to universal)

[日本語](plan/Relaypublisher/issue-122-macos-optional-architecture_ja)

## Tracking

- Parent issue: [#122](https://github.com/kkamegawa/Relaypublisher/issues/122)
- Sub-issues: [#123](https://github.com/kkamegawa/Relaypublisher/issues/123) (validation/resolver),
  [#124](https://github.com/kkamegawa/Relaypublisher/issues/124) (staging/packaging/publish plumbing),
  [#125](https://github.com/kkamegawa/Relaypublisher/issues/125) (documentation)
- Repository design sources: `doc/issues/issue-023-macos-optional-architecture.md` (added by #125),
  `doc/00-overview.md` §3.2/§6.1, `doc/01-manifest-schema.md` §5.3/§5.3.1/§5.7

All three sub-issues land as ordinary (non-stacked) PRs against the same feature branch
(`feature/122-macos-optional-architecture`, based on `feature/116-ci-e2e-integration`).

## Goal

Intune's macOS app resources (`macOSPkgApp` / `macOSLobApp`) have no Graph property for architecture —
`MacOsAppPayloadMapper` never reads `Architecture`. Requiring it on every macOS manifest entry is
friction with no corresponding effect on Intune. This change lets `Platform: macos` app entries omit
`Architecture`; `Platform: windows` is unchanged and keeps mapping `Architecture` to the Graph
`allowedArchitectures` value.

## Manifest contract

```yaml
Apps:
  - Platform: macos
    # Architecture is optional; the effective value when omitted is "universal".
    InstallerType: pkg
    AppType: pkg
    DisplayName: Contoso Tool [macOS]
```

| Platform | `Architecture` | Result |
|---|---|---|
| `windows` | omitted | fail (unchanged) |
| `windows` | `x64` / `arm64` | ok (unchanged) |
| `windows` | `universal` | fail |
| `macos` | omitted | ok — effective value `universal` |
| `macos` | `x64` / `arm64` / `universal` | ok |
| `macos` | `""` / whitespace-only | fail — not treated as omission |

In scope: both `AppType: pkg` and `AppType: lob`, since architecture is a `Platform`-level concept in
this codebase, not an `AppType`-level one.

## Effective-value resolution

A single resolver, `IntuneLobPublisher.Core.Manifests.AppArchitecture.Resolve(AppManifest)`, is the only
place that turns "omitted on macOS" into `"universal"`. Every downstream consumer (app identity, staging
directory naming, management metadata, package metadata, publish result JSON) reads through this
resolver instead of the raw manifest field. The resolver is deliberately not applied at load time and its
result is never written back into the loaded manifest model.

## Hash compatibility

- `AppManifest.Architecture` stays `string?` with no default assigned anywhere in the loader. Canonical
  JSON drops null properties, so an existing macOS manifest that already declares `Architecture`
  (`x64`/`arm64`) keeps a byte-identical `manifestHash`/`inputHash`.
- Because the resolved value is never written back into the model, an omitted `Architecture` and an
  explicit `Architecture: universal` share the same effective identity but hash *differently* — switching
  between the two forms causes exactly one re-package/re-upload (macOS packages can be up to 8 GB).
- `SchemaVersion` stays `"1.0"`.
- `ManifestLoader` ignores unknown properties, so a manifest using the omitted form must be run with a CLI
  version that actually implements this resolver — mixing an old and a new CLI on the same repository can
  make identity/hash disagree.

## Validation changes

- `Architecture`: required + `["x64", "arm64"]` allow-list on `windows` (unchanged); optional (null
  allowed) + `["x64", "arm64", "universal"]` allow-list on `macos`.
- `Requirements.Architecture` becomes **forbidden** for `Platform: macos` — not merely optional as before.
  This is a deliberate validation tightening (the project is still in initial development per `AGENTS.md`,
  so no back-compat shim is added). The existing "must match the app-level Architecture" rule is scoped
  explicitly to `Platform: windows` so it doesn't double-fire with the new forbidden rule.
- The repository-wide identity-uniqueness lint (`ManifestSetValidator`) uses the resolved effective
  architecture, so two macOS entries that both omit `Architecture` (or one omits it while the other
  declares `Architecture: universal`) are still caught as a duplicate identity.

## Existing-app migration (operational note, no code change)

Removing `Architecture: arm64` from an already-published macOS app's manifest changes its identity to
`universal`. The existing app-resolution rules already describe the outcome:

1. The `notes` management-metadata match misses (architecture no longer agrees).
2. If `DisplayName` is unchanged, the `DisplayName` fallback matches and adopts the existing app, rewriting
   its `notes` — the same Intune app and its assignments are kept.
3. The staging directory changes (`macos-arm64` → `macos-universal`) and so does `inputHash`, causing one
   re-package/re-upload.
4. Changing `DisplayName` at the same time breaks the fallback match and creates a second Intune app (the
   same identity-drift failure mode already documented in `doc/06-troubleshooting.md`).

## Scope boundaries

- No `Platform: windows` architecture handling changes, and `universal` is not accepted there.
- No auto-detection of architecture from the packaged binary.
- No migration tooling for already-published macOS apps — the manual path in the section above is the
  supported one.
- No changes to `samples/manifests/**/*.yaml` — existing samples keep declaring `Architecture` explicitly.
- No support for `macOSDmgApp` or other unimplemented Graph app types.
