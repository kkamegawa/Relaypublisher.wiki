# Issue #141: Windows ファイルシステム検出ルール

[English](issue-141-windows-file-detection)

## 追跡情報

- 親: [Issue #141](https://github.com/kkamegawa/Relaypublisher/issues/141)
- マニフェストモデルと検証: [Issue #142](https://github.com/kkamegawa/Relaypublisher/issues/142)
- Microsoft Graph マッピング: [Issue #143](https://github.com/kkamegawa/Relaypublisher/issues/143)
- ドキュメント、検証、リリース: [Issue #144](https://github.com/kkamegawa/Relaypublisher/issues/144)
- ブランチ: `feature/141-windows-file-detection`
- Pull request タイトル: `add: support Windows file-system detection rules`

## 目的

Microsoft Graph の `win32LobAppFileSystemRule` 契約に基づく、Windows Win32 アプリ向けのスクリプト不要なファイル検出を正式に追加します。既存の PowerShell スクリプト検出はマニフェスト移行なしで引き続きサポートします。

最初の利用対象は `intuneapps` リポジトリにある Global Secure Access 2.32.294 の 2 マニフェストです。検出スクリプトを追加・ステージせず、`GlobalSecureAccessClient.exe` のファイルバージョンで検出します。

## マニフェスト契約

`Detection.Type` は `script` と `file` を持つ識別子です。

`script` では `ScriptFile`、`RunAs32Bit`、`EnforceSignatureCheck` の現在の動作を維持し、ファイル検出専用プロパティは拒否します。

`file` では次の形式を使用します。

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

`Path` と `FileOrFolderName` は対象端末上の必須非空値です。`OperationType` と `Operator` は Microsoft Graph v1.0 の値だけを受け付けます。比較を行う操作では `ComparisonValue` が必須です。`exists` 操作では比較値を受け付けず、演算子には `notConfigured` を使用します。スクリプト専用とファイル専用のプロパティは排他的です。macOS の検出動作は変更しません。

## 設計と実装

1. 実装コードを変更する前に、正規の概要とスキーマを更新します。
2. 現在のスクリプトマニフェストとの互換性を維持しつつ、Windows 検出を型安全な script/file バリアントとしてモデル化します。
3. 識別子、必須プロパティ、Graph v1.0 の許容列挙値、操作・演算子・値の組み合わせ、排他的なフィールドを検証します。
4. `ScriptFile` のステージングとハッシュ対象化は script 検出だけに行います。対象端末のファイルシステムパスをリポジトリ内パスとして解決してはいけません。
5. file 検出を `#microsoft.graph.win32LobAppFileSystemRule` にマッピングし、`path`、`fileOrFolderName`、`check32BitOn64System`、`operationType`、`operator`、`comparisonValue` を出力します。
6. script 検出の `#microsoft.graph.win32LobAppPowerShellScriptRule` マッピングと create/update 動作を維持します。
7. 両バリアントと不正な混在入力について、マニフェスト、検証、plan、ステージング、ハッシュ、シリアライズ、create、update の焦点を絞ったテストを追加します。
8. 英語・日本語の利用者向けドキュメントと例を更新します。
9. ビルド、テスト、pack、パッケージ内容検査を行います。正確な成果物を確認した後、既存の draft release と Trusted Publishing ワークフローを使い、追加機能を `v1.1.0` としてリリースします。

## 利用側の検証

新しい `relaypublisher` バージョンが利用可能になった後、`intuneapps` の次のマニフェストだけを更新します。

- `Global-Secure-Access-arm64.yaml`
- `Global-Secure-Access-x64.yaml`

文書化された Global Secure Access 実行ファイルパスと、`2.32.294` に対する `greaterThanOrEqual` バージョン比較を使用します。割り当てとアーキテクチャ別インストーラーは維持します。2 マニフェストに対して `plan`、`validate`、`package`、`publish --dry-run` を実行し、Intune への書き込みが発生しなかったことを確認します。

Intune への本番 publish はこの計画の対象外であり、別途承認が必要です。

## 検証

- 変更した YAML と JSON 成果物を解析します。
- `dotnet build --configuration Release` と Release 構成の全テストを実行します。
- file/script 検出の正常系・異常系テストを実行します。
- `dotnet list package --vulnerable --include-transitive` を実行し、pack した `.nupkg` と `.snupkg` の内容を確認します。
- `git diff --check` を実行し、英語・日本語ドキュメントの対応を確認します。
- `v1.1.0` を利用する前に、GitHub draft release の provenance と 3 つのパッケージ公開先を確認します。
- 利用側の 2 件の dry-run 結果が publish 0 件であることを確認します。
