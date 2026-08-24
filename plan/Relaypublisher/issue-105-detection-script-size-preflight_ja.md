# Issue #105: 検出スクリプトサイズの preflight 検証

[English](plan/Relaypublisher/issue-105-detection-script-size-preflight)

## Tracking

- Parent issue: #105
- Draft PR: #109
- リポジトリ設計正本: `doc/issues/issue-023-detection-script-size-preflight.md`
- #103 のレビューで発見

## Goal

Windows の検出スクリプトが `win32LobAppPowerShellScriptRule.scriptContent` に対して大きすぎる場合、
Graph への書き込みが起きる前(理想的には `validate` / `package` / `publish --dry-run` の段階)に
失敗させる。現状は Graph が create/update を拒否して初めて判明する。

## Design

- Microsoft Learn は `win32LobAppPowerShellScriptRule.scriptContent` 自体の上限を明記していない。
  兄弟リソースファミリーである `win32LobAppInstallPowerShellScript` /
  `win32LobAppUninstallPowerShellScript`(`mobileAppContentScript.content`)は "a maximum size limit
  of 100KB" と明記されている。同じ app リソースファミリーの PowerShell スクリプト系プロパティである
  ことから保守的な代用値として採用するが、検出ルール自身の上限として公式確認されたものでは
  **ない**ことを、コードコメントと `doc/01-manifest-schema.md` の両方に明記する。
- 既定の閾値: 100 KB(102,400 バイト、base64 化前の生スクリプトサイズ)。
- 配置は実装時に `ManifestAssetValidator` か
  `WindowsAppPublisher.EnsureMappableAsync`/`ReadDetectionScriptAsync` のいずれかで決定する。
  `EnsureMappableAsync` は `publish --dry-run` でも呼ばれる経路のため、そこに置けば dry-run の
  カバレッジも自動的に得られる。
- 失敗メッセージにはファイル名・実サイズ・上限を含める。

## Verification

- 閾値未満のスクリプトはそのまま通る。
- 閾値超過のスクリプトは、`publish` と `publish --dry-run` の両方で、Graph 呼び出し前に明確な
  メッセージで失敗する。
- `dotnet build` / `dotnet test`。

## Scope boundaries

- base64 エンコード方式や検出ルールの形は変更しない。
- 超過スクリプトの圧縮・切り詰めは行わない(fail-fast のみ)。
