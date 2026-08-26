# Issue #112: macOS PKG detection primary bundle の指定

[English](plan/Relaypublisher/issue-112-macos-primary-bundle-selection)

## Tracking

- Parent issue: #112
- リポジトリ設計正本: `doc/issues/issue-022-macos-primary-bundle-selection.md`、`doc/00-overview.md` §6.21、`doc/01-manifest-schema.md` §5.4.3

## Goal

macOS PKG(`macOSPkgApp` / `macOSLobApp`)は 1 つの pkg に複数の app を同梱することがある。例えば
Microsoft Global Secure Access クライアントの pkg は Microsoft AutoUpdate(MAU)を同梱する。Intune は
`IncludedApps` の**先頭要素**を検出・レポートの primary(pkg では `primaryBundleId` /
`primaryBundleVersion`、lob では top-level `buildNumber` / `versionNumber`)として使うため、同梱 updater が
先頭に来る、または manifest 編集で順序が入れ替わると、意図しない app のバージョンで検出が行われる。

本フェーズは設計のみ: manifest schema、ドキュメント、サンプル manifest、本 plan ページ。`src/` の変更は
無く、実装は `doc/issues/issue-022-macos-primary-bundle-selection.md` からスコープした後続作業として
別途行う。

## Manifest 契約

任意の `Detection.PrimaryBundleId`(nullable `string?`)を追加し、`IncludedApps` の中から primary にする
entry を選択できるようにする。`AppType: pkg` / `lob` の両方に適用する。

```yaml
Detection:
  IgnoreAppVersion: true
  PrimaryBundleId: com.microsoft.globalsecureaccess
  IncludedApps:
    - BundleId: com.microsoft.globalsecureaccess.client
      BundleVersion: 1.2.3
```

| Manifest の値 | 動作 |
|---|---|
| 省略 | 現行どおり `IncludedApps[0]` が primary。`inputHash` も不変 |
| 指定・一致 1 件 | 一致 entry が primary。Graph payload では先頭へ並べ替え |
| 指定・一致 0 件または 2 件以上 | validation error |

- マッチは完全一致 **または** セグメント境界の前置一致: `entry.BundleId == PrimaryBundleId` または
  `entry.BundleId` が `PrimaryBundleId + "."` で始まる(Ordinal、大文字小文字区別)。これにより
  `com.microsoft.global` が `com.microsoft.globalsecureaccess.*` に誤爆しない。
- `Platform: windows` の app entry に `PrimaryBundleId` を指定すれば validation error。
- 空文字・空白のみであれば validation error。
- `IgnoreAppVersion` とは独立に併用可能: `PrimaryBundleId` は「どの app を primary にするか」、
  `IgnoreAppVersion` は「primary のバージョンを検出に使うか」という別軸の設定。
- **同梱 updater の除外は除外リストではなく「書かないこと」で行う**: `IncludedApps` に列挙しなければよい。
  これは unmanaged PKG app に対する Microsoft の公式ガイダンス(`includedApps` には実際にインストールされる
  app のみを列挙すべきこと、列挙した app がインストールされていなければ install status が success を
  報告しないこと)に従う。`ExcludeBundleIds` のようなフィールドや組み込みの既知 updater denylist は
  持たない(下記「対象外」参照)。

## Hash 互換性

`Categories`(issue #99 / `doc/issues/issue-021-intune-app-categories.md`)と同じ契約とする。

- `Detection.PrimaryBundleId` は `string?`(初期値なし)。canonical manifest JSON は null property を
  落とすため、この field を宣言していない manifest の `manifestHash` / `inputHash` は byte 単位で不変。
- 指定すると `inputHash` が変わり、再 package / 再 upload(macOS PKG は最大 8 GB)が発生する — detection
  修正のための意図的な republish。
- `ManifestLoader` は `IgnoreUnmatchedProperties()` のため、旧 CLI(field を無視する)と新 CLI を
  交互に実行すると hash が振動する。この field を使い始めたら CI と手元の CLI バージョンを揃えること。
- `SchemaVersion` は `"1.0"` のまま(additive optional field)。

## pkg introspection(ダウンロード時の複数 bundle 検査)

manifest だけでは `.pkg` が実際に何を同梱しているか分からない。設計では `package` / `publish`(source が
既にローカルにある場合は `validate` でも)でダウンロードした pkg を検査することも定める。

- pkg(xar アーカイブ)の TOC にある `Distribution` / `PackageInfo` XML から
  `<bundle id="..." CFBundleShortVersionString="...">` を読み取り、同梱 bundle 一覧を列挙する。
  payload(cpio.gz)の展開や `pkgutil` への依存は不要。`System.IO.Compression` + `System.Xml` のみで
  実装可能なため、どの OS の CI ランナーでも動く。
- 検出結果と manifest を突合する:

  | 条件 | 結果 |
  |---|---|
  | pkg 内に複数 bundle があり `PrimaryBundleId` 省略 | warning |
  | manifest / `PrimaryBundleId` の bundle id が pkg 内に見つからない | warning |
  | `PrimaryBundleId` 指定済みで一致 bundle が pkg 内にも存在 | 警告なし |

- **確認と `--force`**:

  | 実行環境 | 挙動 |
  |---|---|
  | 対話実行(TTY) | warning 表示後、続行確認([y/N])。拒否時は exit code 非 0 で中断 |
  | `--force` 指定時 | 確認せず warning ログのみで続行。CI を妨げない |
  | `--force` なしの非対話環境 | 安全側に倒して fail し、`--force` の付与を促す |

- 現行 pipeline は FluentValidation の Warning severity を CLI 出力に伝搬させていないため、warning の
  伝搬・確認プロンプト・`--force` はいずれも実装フェーズの作業。

## ドキュメントとサンプル

- `doc/00-overview.md` §6.21(新設)に決定事項を記録。§6.13 から参照。
- `AGENTS.md` の不変条件に `Detection.PrimaryBundleId` の言及を追加。
- `doc/01-manifest-schema.md` §5.4.3(新設)に field 定義・マッチ規則・validation 表・pkg introspection・
  hash 互換性を記述。§5.3 の例と §5.7 の mapping 表も更新。
- `samples/manifests/global-secure-access-macos-arm64.yaml`(参照専用、架空 source)で `PrimaryBundleId`
  の使用例を示す。Microsoft AutoUpdate は意図的に `IncludedApps` から除いている。
- `samples/manifests/README.md` / `README_ja.md` に表の新行と「Primary bundle selection」節を追加。

## 対象外

- 既知 updater(`com.microsoft.autoupdate*` 等)を判定する組み込みの denylist や、それに基づく自動警告。
- pkg から検出した bundle による manifest の自動生成。
- `IncludedApps` の暗黙フィルタ(除外は常に manifest に「書かない」ことで行う)。
- manifest ファイル自体の並べ替え(並べ替えは生成される Graph payload に対してのみ行う)。
- pkg payload(cpio.gz)の展開やディスク上ファイルの検証(TOC の宣言情報のみを信頼する)。
- 実装(`DetectionManifest.cs`、`ManifestValidator.cs`、`MacOsAppPayloadMapper.cs`、新規 pkg TOC reader、
  CLI の確認プロンプト・`--force`、各種テスト)は本設計フェーズの対象外。
