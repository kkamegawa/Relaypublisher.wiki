# Issue #173: Homebrew tap distribution for macOS

[日本語](plan/Relaypublisher/issue-173-homebrew-tap-distribution_ja)

## Tracking

- Parent issue: #173
- Repository design source: `doc/issues/issue-173-homebrew-tap-distribution.md`, `doc/00-overview.md` 6.17,
  `doc/03-ci-github-actions.md` 12a, `doc/adr/ci-release.md` (2026-09-15)

## Goal

Let macOS users on Apple silicon install, upgrade, and remove `relaypublisher` with Homebrew. The tap is
owned by this project, not homebrew-core or homebrew-cask, and the formula installs the binary straight
from this repository's GitHub Releases.

## Decisions

| Item | Decision |
|---|---|
| Tap location | Separate repository `kkamegawa/homebrew-tap` (`brew install kkamegawa/tap/relaypublisher`) |
| Package type | Formula, not Cask |
| Architecture | Apple silicon (`osx-arm64`) only; Intel is rejected by `depends_on arch: :arm64` |
| Operating systems | macOS only; Linux keeps using `dotnet tool` |
| Channel | Stable releases only |
| Update flow | `release-publish.yml` opens a pull request against the tap; a human merges it after the tap CI passes |
| Tap credential | GitHub App installed only on the tap |

## Rationale

- Homebrew quarantines cask downloads but not formula downloads, and Homebrew 5.0 removed
  `--no-quarantine`. The single-file app is not signed with a Developer ID and not notarized (it
  carries only an ad-hoc signature), so only a formula installs it without Gatekeeper blocking it.
- Apple silicon will not run arm64 code that has no signature at all. The .NET 10 SDK ad-hoc signs
  osx-arm64 single-file bundles on non-macOS hosts (dotnet/runtime#110417), so the ubuntu release build
  stays as it is, and the tap CI checks the signature on every change.
- Homebrew 6.0 requires trusting a third-party tap before it loads: `brew tap kkamegawa/tap`, then
  `brew trust --tap kkamegawa/tap` (`brew tap` has no `--trust` option).
- Homebrew 7.0 deprecated `post_install` in third-party taps, so the formula does not use it.
- Homebrew 7.0 moved Intel macOS to Tier 3 (support ends 2027-09), which matches arm64-only.
- Keeping the tap out of this repository means users need no tap URL, and releases never require a
  bot commit on main.

## Implementation

### This repository

1. Design first: `doc/00-overview.md` 6.17, `doc/03-ci-github-actions.md` 12a (tap job, secrets, GitHub
   App setup, Gatekeeper note), ADR entry and index, `doc/issues/issue-173-...`, and the out-of-scope
   pointer in `doc/issues/issue-019`.
2. `tools/New-HomebrewFormula.ps1` (PowerShell 7.3+): takes `-Version`, `-Sha256SumsPath`, `-Repository`,
   `-OutputPath`; picks exactly one `relaypublisher-<version>-osx-arm64.zip` line (with or without `./`);
   rejects prereleases, malformed repositories, and missing, duplicated, or malformed checksum lines;
   writes a BOM-less LF formula. The download URL is built from the parameters, never hard-coded.
3. `tests/Tools/HomebrewFormula.Tests.ps1`, run from `ci.yml` next to `YamlCreate.Tests.ps1`.
4. `release-publish.yml`:
   - `guard` also outputs `stable` and `mac-archive`.
   - A new `update-homebrew-tap` job (`if: stable`, `environment: release`, independent of
     `push-packages`) checks that exactly one archive and one `SHA256SUMS.txt` are attached, downloads
     them by exact name, and verifies the archive hash.
   - It renders the formula and mints a GitHub App token scoped to `homebrew-tap` with contents and
     pull requests write.
   - It rebuilds branch `relaypublisher-<version>` from the tap's default branch, force pushes it, and
     opens a pull request unless one is already open. If the default branch already pins that version
     or a newer one, it does nothing, so it never opens a downgrade pull request.
   - Secrets: `HOMEBREW_TAP_APP_CLIENT_ID`, `HOMEBREW_TAP_APP_PRIVATE_KEY`.
5. User docs: `README.md` / `README_ja.md`, `doc/05-operation.md` / `_ja` 0 (trust, install, upgrade,
   pin, uninstall, the arm64-only rule, stable-only, and the `PATH` conflict with the NuGet global tool).

### Tap repository (new)

- `Formula/relaypublisher.rb`, first generated for v1.1.1.
- `.github/workflows/tests.yml`, based on the `brew tap-new` template, on `macos-26`: `brew test-bot`,
  plus `codesign --verify --strict` and `relaypublisher --version` on the installed binary.
- `README.md` / `README_ja.md`, `LICENSE` (MIT), `SECURITY.md`.
- Manual steps for the repository owner: create the repository and the GitHub App (Contents and Pull
  requests: read and write, installed only on the tap), register the secrets in the `release`
  environment, and protect the default branch by requiring the `test-bot` check (the job name in the
  `brew test-bot` workflow; the workflow name itself never matches a check).

## Verification

1. The formula script tests pass locally and in CI.
2. The first tap pull request (v1.1.1) passes `brew test-bot`, `codesign --verify`, and
   `relaypublisher --version`.
3. The next stable release opens a tap pull request, whose CI passes. After merging, the CLI installs and
   runs on an Apple silicon Mac (`brew tap kkamegawa/tap`, `brew trust --tap kkamegawa/tap`,
   `brew install relaypublisher`), and `brew upgrade relaypublisher` works.
4. A prerelease skips the tap job.
5. Rerunning the job does not open a second pull request, and an older release than the one the tap
   pins opens no downgrade pull request.
