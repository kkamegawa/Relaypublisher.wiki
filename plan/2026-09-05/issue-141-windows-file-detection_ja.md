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

### サポートする操作種別

`v1.1.0` がサポートするのは `exists` と `version` だけです。Graph は `modifiedDate`、`createdDate`、`sizeInMB` も定義していますが、それぞれ固有の比較値形式ルールとテストが必要なため、未検証のまま出荷せず後続 issue に送ります。

| `OperationType` | `Operator` | `ComparisonValue` |
| --- | --- | --- |
| `exists` | 指定不可 | 指定不可 |
| `version` | 必須。比較演算子 6 種のいずれか | 必須。各パート1〜5桁、全体で1〜4パートの数値バージョン (`^\d{1,5}(\.\d{1,5}){0,3}$`) |

`notConfigured` は `operationType` と `operator` の双方で Graph 上は正当な値ですが、Graph 側の「未設定」センチネルです。マニフェストで指定すると端末上で決して一致しないルールになり、毎回再インストールされる形で現れます。したがってマニフェスト入力としては拒否し、`exists` に対しては mapper が `operator: notConfigured` を合成します。

`Operator` の許容値は `equal`、`notEqual`、`greaterThan`、`greaterThanOrEqual`、`lessThan`、`lessThanOrEqual` です。他のマニフェスト列挙値と同様、大文字小文字を区別します。

### パスと名前のルール

`Path` と `FileOrFolderName` は必須で、いずれも**対象端末**を指し、リポジトリを指すものではありません。

- `Path` はドライブ起点のパス (`C:\Program Files\Contoso`)、ルート相対パス (`\Program Files\Contoso`)、UNC パス (`\\server\share\Contoso`)、環境変数起点のパス (`%ProgramFiles%\Contoso`) を受け付けます。環境変数は Intune が端末上で展開し、`Check32BitOn64System` が true の場合は 32 ビットコンテキストで展開します。
- `FileOrFolderName` は単一の末端名です。ディレクトリ区切りは含められません。ディレクトリ部分は `Path` に移してください。
- ワイルドカード (`*`、`?`) は双方で拒否します。Intune は展開しないため、ワイルドカードは黙って一致しなくなります。
- `<`、`>`、`"`、`|`、制御文字を含む場合、および前後に空白がある場合も拒否します。

`Path` を `PathSafety` に通してはいけません。`PathSafety.ResolveWithin` はリポジトリルートに結合し、`IsSafeRelativePath` はルート付きパスを拒否するため、適用すると上記の正当な値をすべて拒否し、意味論的にも誤りです。そのため妥当性判定ヘルパーは `PathSafety` ではなく `ManifestValues` に置き、境界を明示します。

スクリプト専用プロパティとファイル専用プロパティは双方向で排他的です。macOS の検出動作は変更せず、`Platform: macos` ではファイル専用プロパティを拒否します。

## 設計と実装

1. 実装コードを変更する前に、正規の概要とスキーマ (`doc/00-overview.md`、`doc/01-manifest-schema.md`、`doc/02-dotnet-architecture.md`) を更新します。
2. 現在のスクリプトマニフェストとの互換性を維持しつつ、Windows 検出を型安全な script/file バリアントとしてモデル化します。`DetectionManifest` に追加するプロパティはすべて nullable にします (項目 8 を参照)。
3. 識別子、必須プロパティ、許容する操作種別・演算子の部分集合、操作・演算子・比較値の組み合わせ、操作種別ごとの比較値形式、対象端末のパスと名前のルール、排他的なフィールドを検証します。
4. `Detection.ScriptFile` の読み取りは `Type: script` のときだけ行います。`WindowsAppPublisher.ReadDetectionScriptAsync` は現在 `Detection!.ScriptFile!` を無条件に参照して `PathSafety.ResolveWithin` に渡しているため、検出種別で分岐し `Type: file` では null を返す必要があります。パス欠落を黙認するのではなく、種別によってスキップします。`WindowsStagingService` と `PlanService.EnumerateReferencedFiles` は既に `Detection?.ScriptFile is { }` で保護されており変更不要です。
5. `Win32LobAppPayloadMapper.Map` の `detectionScriptContent` 引数を `string?` に変更し、検証済みの `Detection.Type` で分岐します。既定の分岐は例外を投げるため、マッピング分岐を追加せずに検出種別を増やしても PowerShell ルールが黙って出力されることはありません。この経路は `EnsureMappableAsync`、`CreateAppAsync`、`UpdateAppAsync` から到達し、`--dry-run` も `EnsureMappableAsync` を呼ぶため、dry-run でもマッピング全体が fail-closed で検証されます。
6. file 検出を `#microsoft.graph.win32LobAppFileSystemRule` にマッピングし、`ruleType` を `detection` に固定して、`path`、`fileOrFolderName`、`check32BitOn64System`、`operationType`、`operator`、`comparisonValue` を出力します。
7. `rules` ペイロードを多態化します。`Win32LobAppPayload.Rules` は現在 `List<Win32LobAppDetectionRulePayload>` であり、System.Text.Json は宣言型でシリアライズするため、基底型のリストにすると派生プロパティが黙って欠落します。`ruleType` を持つ抽象型 `Win32LobAppRulePayload` を導入し、`[JsonPolymorphic(TypeDiscriminatorPropertyName = "@odata.type")]` とルールごとの `[JsonDerivedType]` を付与し、派生型から手書きの `@odata.type` プロパティを削除し (識別子と衝突するプロパティはビルド時ではなく最初の Graph 呼び出しで例外になります)、`Win32LobAppDetectionRulePayload` を `Win32LobAppPowerShellScriptRulePayload` にリネームし、`Rules` の要素型を変更します。識別子は先頭に出力されるため既存のスクリプトルールの wire format は変わりません。テストの JSON フィクスチャは `@odata.type` を先頭に置く必要があります。
8. 決定的な入力ハッシュを安定させます。`InputHashCalculator` は null を除外するため、追加するプロパティはすべて nullable でなければなりません (特に `bool? Check32BitOn64System`)。そうしないと既存の全マニフェストのハッシュが変わり、全アプリが再 publish されます。これはテストで固定します。意図的な非対称にも注意してください。`file` 検出では検出条件がマニフェストのフィールドなので、変更するとハッシュが変わり再 publish されます。`script` 検出ではスクリプト本文は引き続きハッシュ対象外です (`doc/00-overview.md` 6.7)。
9. script 検出の `#microsoft.graph.win32LobAppPowerShellScriptRule` マッピングと create/update 動作を維持します。
10. 両バリアントと不正な混在入力について、焦点を絞ったテストを追加します。検証節を参照してください。
11. 利用者向けドキュメント、サンプル、リポジトリ記録を更新します。
    - 正本 (日本語のみ): `doc/00-overview.md`、`doc/01-manifest-schema.md` (Windows の例と Windows の Graph マッピング表)、`doc/02-dotnet-architecture.md` (`DetectionManifest` の宣言)。
    - 英語・日本語の対: `README.md` / `README_ja.md`、`doc/05-operation.md` / `_ja`、`doc/06-troubleshooting.md` / `_ja`、`doc/07-local-e2e.md` / `_ja`、`samples/manifests/README.md` / `README_ja.md`。
    - サンプル: Windows の `Type: file` サンプルは 1 件も存在しません。1 件追加し、カタログ表を両言語で更新します。
    - 記録: 先に `doc/00-overview.md` の該当する設計判断を更新し、続いて `doc/adr.md` に決定を、`doc/task.md` に作業結果を記録します。
12. ビルド、テスト、pack、パッケージ内容検査を行います。正確な成果物を確認した後、既存の draft release と Trusted Publishing ワークフローを使い、追加機能を `v1.1.0` としてリリースします。

## リリース境界

この計画の Relaypublisher 側の完了条件は、`v1.1.0` が 3 つのパッケージ公開先すべてに到達することです。`intuneapps` の利用側マニフェストの更新と dry-run は、別リポジトリでの後続作業として以下に分離します。

## 利用側の検証 (別リポジトリ)

新しい `relaypublisher` バージョンが利用可能になった後、`intuneapps` の次のマニフェストだけを更新します。

- `Global-Secure-Access-arm64.yaml`
- `Global-Secure-Access-x64.yaml`

文書化された Global Secure Access 実行ファイルパスと、`2.32.294` に対する `greaterThanOrEqual` バージョン比較を使用します。割り当てとアーキテクチャ別インストーラーは維持します。2 マニフェストに対して `plan`、`validate`、`package`、`publish --dry-run` を実行し、Intune への書き込みが発生しなかったことを確認します。

Intune への本番 publish はこの計画の対象外であり、別途承認が必要です。

## 検証

- 変更した YAML と JSON 成果物を解析します。
- `dotnet build --configuration Release` と Release 構成の全テストを実行します。
- file/script 検出の正常系・異常系テストを実行します。
  - シリアライズ: file ルールがルールオブジェクトの先頭プロパティとして `@odata.type` を `#microsoft.graph.win32LobAppFileSystemRule` の値で出力すること。script ルールの wire format が不変であること。両種を含む `rules` リストが各々の識別子付きで出力されること (宣言型の回帰)。
  - mapper: `exists` が `operator: notConfigured` と null の `comparisonValue` を生成すること。`version` が演算子と値をそのまま転記すること。`Check32BitOn64System` 省略時に false になること。`Type: file` がスクリプト内容 null でマップできること。`Type: script` で内容が null なら例外になること。マッピングのない `Detection.Type` が例外になること。
  - publisher: ファイルが 1 つも存在しないリポジトリルートに対して `Type: file` の `EnsureMappableAsync` が成功し、ディスクに触れないことを証明すること。`Type: script` でスクリプトが存在しない場合は従来どおり `ManifestLoadException` になること。
  - 検証: `exists` と `version` の正常系マニフェスト。両列挙値での `notConfigured` の拒否。`exists` に `Operator` または `ComparisonValue` を付けた場合の拒否。`version` で `ComparisonValue` が欠落または非数値の場合の拒否。相対パス、閉じていない `%`、ワイルドカードの `Path` の拒否と、ドライブ起点・UNC・`%ProgramFiles%` 形式の許容。区切りやワイルドカードを含む `FileOrFolderName` の拒否。スクリプト専用とファイル専用フィールドの双方向の拒否。macOS への影響がないこと。未サポート種別のメッセージが `script, file` を列挙すること。
  - ハッシュ・ステージング・plan: 変更していない script 検出マニフェストのハッシュがモデル変更の前後で同一であること。`ComparisonValue` だけが異なる 2 つの file 検出マニフェストのハッシュが異なること。`ScriptFile` のない `Type: file` のアプリがステージングを通ること。
- `dotnet list package --vulnerable --include-transitive` を実行し、pack した `.nupkg` と `.snupkg` の内容を確認します。
- `git diff --check` を実行し、英語・日本語ドキュメントの対応を確認します。
- `v1.1.0` を利用する前に、GitHub draft release の provenance と 3 つのパッケージ公開先を確認します。
- 利用側の 2 件の dry-run 結果が publish 0 件であることを確認します。なお `publish --dry-run` は検出ルールを出力しないため、マップされたルールの内容は dry-run の出力ではなく、単体テストと `EnsureMappableAsync` の fail-closed 動作で担保します。

## 対象外

- `modifiedDate`、`createdDate`、`sizeInMB` の操作種別。
- レジストリと MSI 製品コードによる検出。
- Requirement ルール。生成するのは detection ルールだけです。
- `plan` や `publish --dry-run` の出力への検出ルールの表示。
- Global Secure Access の本番 Intune への publish。
