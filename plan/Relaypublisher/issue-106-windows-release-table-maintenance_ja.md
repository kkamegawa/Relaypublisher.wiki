# Issue #106: WindowsReleaseTable の 25H2/26H1 対応

[English](plan/Relaypublisher/issue-106-windows-release-table-maintenance)

## Tracking

- Parent issue: #106
- Draft PR: #110
- リポジトリ設計正本: `doc/issues/issue-024-windows-release-table-maintenance.md`
- #103 のレビューで発見

## Goal

`WindowsReleaseTable` に不足している Windows 11 25H2 のビルド番号マッピングを追加し、今後の年次
Feature Update で同じ不足が発生しないよう保守用の参照先コメントを残す。

## Design

- Microsoft Learn(`windows/release-health/windows11-release-information`、
  `windows/release-health/supported-versions-windows-client`)によれば、Windows 11 25H2
  (ビルド 26200)は 2025-09-30 から一般提供されており、現在のテーブルに欠落している。
  `["10.0.26200"] = "Windows11_25H2"` を追加する。既存エントリすべてが従う
  `Windows11_<マーケティングバージョン>` パターンをそのまま踏襲するため確度は高い。
- Windows 11, version 26H1(ビルド 28000、2026-02-10 GA)は新しいデバイス向けに限定提供される
  特殊リリースで、既存デバイスへの Feature Update としては提供されない。Intune の
  `minimumSupportedWindowsRelease` がこのビルドに `Windows11_26H1` という慣習値を割り当てているかは
  **未確認**(Microsoft Learn の win32LobApp サンプルは `Windows11_23H2` までしか例示していない)。
  実テナントの Win32 アプリ作成 UI(または更新された Graph ドキュメント)で確認してから追加する。
  推測で追加しない。
- `WindowsReleaseTable` の先頭に、上記 2 つの Learn URL を今後のビルド番号追加時の一次情報源として
  指す短い保守コメントを追加する。

## Verification

- `Map("10.0.26200")` が `"Windows11_25H2"` を返す。
- 既存の「未知ビルドで `UnsupportedWindowsBuildException`」テストは引き続き成功する。
- `dotnet build` / `dotnet test`。

## Scope boundaries

- fail-fast 設計(近似値フォールバックなど)は変更しない。
- 過去の Windows 10 ビルド欠落の網羅的な補完は行わない。今回不足しているテーブル末尾のみ対応する。
