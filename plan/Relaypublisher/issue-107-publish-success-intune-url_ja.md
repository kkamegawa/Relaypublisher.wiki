# Issue #107: publish 成功時の Intune URL 出力

[English](plan/Relaypublisher/issue-107-publish-success-intune-url)

## Tracking

- Parent issue: #107(新機能)
- Draft PR: #111
- リポジトリ設計正本: `doc/issues/issue-025-publish-success-intune-url.md`
- #103 のフォローアップと合わせて依頼

## Goal

Windows / macOS のアプリエントリが publish に成功したら、その Intune 管理センター上のアプリ詳細
URL を標準出力(既存ロガー、Information レベル)に表示する。オペレーターや CI ログが、管理センター
の検索欄でアプリを探さなくても結果を直接開けるようにする。

## Design

- **重要な未確定事項**: Intune 管理センターのアプリ詳細ディープリンク形式は Microsoft Learn に
  ドキュメント化されていない(Graph API ではなく管理センター SPA 内部のルーティング規約であるため)。
  コミュニティ由来の情報では旧 Azure ポータル形式
  `https://endpoint.microsoft.com/#blade/Microsoft_Intune_Apps/SettingsMenu/2/appId/{appId}` が
  確認できるが、リブランド後の現行コンソール(`https://intune.microsoft.com`)がどの URL 形式を
  使うかは **未検証**。誤った URL は何も出さないより悪いため、実装前に実テナントで確認すること。
- 未確定要素を `IntuneAppUrlBuilder` のような小さな独立関数に閉じ込める(入力: `appId`、必要なら
  Graph 上のアプリ種別。出力: URL 文字列)。こうしておけば、唯一未検証の「正確な URL テンプレート」
  だけを、後から publish フロー本体に触れずに修正できる。
- CLI のアプリごとの成功報告経路(`PublishComposition`/`PublishCommand`)にこのビルダーを組み込み、
  エントリの outcome が `PublishOutcome.Published` のときだけ既存ロガー(Information レベル)で
  出力する。
- 実際に publish されたエントリのみ出力する(skip / dry-run / failed には出力しない)。CLI の
  既存方針(`N published, N skipped...` サマリ行と同様、「実際に起きたことだけを表示する」)に
  合わせる。

## Verification

- マージ前に実 Intune テナントでディープリンクのテンプレートを検証する。
- `IntuneAppUrlBuilder` の単体テスト(appId を与えたときの URL 形状)。
- `PublishComposition` レベルのテストで、`Published` のエントリだけに URL 行が出力されることを確認する。
- `dotnet build` / `dotnet test`。

## Scope boundaries

- URL をブラウザで自動的に開く機能は含まない。
- skip / failed エントリへの URL 出力は行わない。
