# Issue #106: WindowsReleaseTable 25H2/26H1 update

[日本語](plan/Relaypublisher/issue-106-windows-release-table-maintenance_ja)

## Tracking

- Parent issue: #106
- Draft PR: #110
- Repository design source: `doc/issues/issue-024-windows-release-table-maintenance.md`
- Found during review of #103

## Goal

Add the missing Windows 11 25H2 build-to-release mapping to `WindowsReleaseTable`, and leave a
maintenance pointer so future annual Feature Updates don't silently go unsupported until a user hits
`UnsupportedWindowsBuildException` in production.

## Design

- Per Microsoft Learn (`windows/release-health/windows11-release-information`,
  `windows/release-health/supported-versions-windows-client`), Windows 11 25H2 (build 26200) has been
  generally available since 2025-09-30 and is missing from the table. Add
  `["10.0.26200"] = "Windows11_25H2"` — high confidence, since the naming follows the unbroken
  `Windows11_<marketing version>` pattern of every prior entry.
- Windows 11, version 26H1 (build 28000, GA 2026-02-10) is a specialized release scoped to new devices
  only, not offered as an in-place update. Whether Intune's `minimumSupportedWindowsRelease` free-form
  string has an established `Windows11_26H1` value is **unconfirmed** — Microsoft Learn's win32LobApp
  examples only go up to `Windows11_23H2`. Verify against a live tenant's Win32 app creation UI (or
  updated Graph docs) before adding it; do not guess.
- Add a short maintenance comment atop `WindowsReleaseTable` pointing at the two Learn URLs above as the
  source of truth for future build numbers.

## Verification

- `Map("10.0.26200")` returns `"Windows11_25H2"`.
- Existing "unknown build throws `UnsupportedWindowsBuildException`" test continues to pass.
- `dotnet build` / `dotnet test`.

## Scope boundaries

- No change to the fail-fast design (no fuzzy/nearest-match fallback).
- No backfill of historical Windows 10 build gaps — only the currently-missing tip of the table.
