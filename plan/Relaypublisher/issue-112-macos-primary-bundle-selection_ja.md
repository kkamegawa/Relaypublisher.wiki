# Issue #112: macOS PKG detection primary bundle の指定

[English](plan/Relaypublisher/issue-112-macos-primary-bundle-selection)

## Tracking

- 親 issue: [#112](https://github.com/kkamegawa/Relaypublisher/issues/112)
- 設計 PR: [#113](https://github.com/kkamegawa/Relaypublisher/pull/113)
- リポジトリ設計正本: `doc/issues/issue-022-macos-primary-bundle-selection.md`、
  `doc/00-overview.md` §6.21、`doc/01-manifest-schema.md` §5.4.3、
  `doc/02-dotnet-architecture.md` §9.9–§9.11

実装は、レビュー可能な機能単位ごとに次の stacked issue として分割する。実装 PR の番号は作成後に
記載するため、現時点では `(pending)` とする。

| 順序 | Issue | 機能単位 | ブランチ | Base | PR |
|---|---|---|---|---|---|
| 0 | #112 | 設計と受入条件 | `docs/112-macos-primary-bundle-selection` | `main` | [#113](https://github.com/kkamegawa/Relaypublisher/pull/113) |
| 1 | #114 | Foundation: manifest selector と Graph mapping | `feature/114-macos-primary-bundle-foundation` | `docs/112-macos-primary-bundle-selection` | [#117](https://github.com/kkamegawa/Relaypublisher/pull/117) |
| 2 | #115 | Secure PKG inspector と artifact integrity | `feature/115-macos-pkg-inspector` | `feature/114-macos-primary-bundle-foundation` | [#118](https://github.com/kkamegawa/Relaypublisher/pull/118) |
| 3a | #116 | CLI preflight・`--force` warning gate | `feature/116-publish-preflight-force` | `feature/115-macos-pkg-inspector` | [#120](https://github.com/kkamegawa/Relaypublisher/pull/120) |
| 3b | #116 | CI の CLI version pin・protected `forceWarnings`・docs | `feature/116-ci-e2e-integration` | `feature/116-publish-preflight-force` | [#121](https://github.com/kkamegawa/Relaypublisher/pull/121) |

各実装ブランチは直前のブランチを base とする。#115 は #114 より前に、#116 は #115 より前に merge
してはならない。後段の PR が前段に属する型、metadata、CLI option を暗黙に追加してはならない。#116 自体は、
上表で当初想定していた単一の `feature/116-macos-primary-bundle-operations` ブランチではなく、CLI 側
(preflight/force)と CI/doc 側が独立してレビュー可能な単位だったため、2 本の stacked PR に分割した。

### #116 実装状況(2026-08-26)

PR #120 で CLI 側を完全実装した: `PublishPreflight`(全 entry・zero Graph write の artifact 再検証)、
`package`/`publish` への `--force`、TTY `[y/N]`/非対話 gate(`SemanticWarningGate`)、batch の最初の
Graph 呼び出し前の明示的 tenant 検証、result file への追加専用 field `warningCodes`/`forceAcknowledged`、
未実装だった `NoBundlesDetected` warning。789 テストが成功(既存 762 + 新規 27)。`dotnet build`/
`git diff --check` もクリーン。

PR #121 では、参照サンプル `workflows/github-actions/publish-intune-apps.yml` /
`workflows/azure-pipelines/azure-pipelines.yml` をこの設計(CLI version pin、protected `forceWarnings` →
`production-force` environment gate)に合わせ、`doc/adr.md`/`doc/task.md`/`doc/05-operation.md`/
`doc/07-local-e2e.md`(英日)を更新した。

**リポジトリへ未反映**: credential-free な `macos-pkg-fixtures` job(`.github/workflows/ci.yml` 用)と、
新規の protected `.github/workflows/intune-e2e.yml`。実装セッションのツール権限が `.github/` への書き込みを
ブロックしたため、両方の YAML はリポジトリオーナーへ直接渡した。これらの反映と、required reviewers を設定した
`intune-e2e` GitHub Environment・disposable tenant 用 federated credential の作成は、下記「CI and E2E
acceptance」に書かれた protected manual E2E を実際に走らせる前提として、引き続き対応が必要な作業として残る。

## Goal

macOS PKG(`macOSPkgApp` / `macOSLobApp`)は、1つの pkg に複数の application を同梱できる。Intune は
同梱 application の先頭を検出・レポートの primary として使うため、updater が先頭に並ぶ、または
manifest の順序が変わると、意図しない application と version が検出対象になる。

この設計では primary を明示的に選択し、ダウンロードした artifact の metadata を検証してから信頼し、
対話実行と CI publish の両方を安全にする。manifest ファイル自体は書き換えず、生成する Graph payload
だけを並べ替える。

## Manifest 契約

`Detection.PrimaryBundleId` は nullable な任意の string であり、`AppType: pkg` と `AppType: lob` の
`Detection.IncludedApps` から primary entry を選択する。

`IncludedApps` の version field は次の契約とする。

- `BundleVersion` は `CFBundleShortVersionString`。`macOSPkgApp` では Graph の
  `primaryBundleVersion` に、`macOSLobApp` では selected top-level app の `buildNumber` と、各
  `childApps` entry の `buildNumber` に対応する。
- `BundleBuildVersion` は `CFBundleVersion`。`AppType: lob` では必須で、selected top-level app と
  各 `childApps` entry の Graph `versionNumber` に対応する。`AppType: pkg` では任意であり、PKG の
  Graph payload にはコピーしない。
- 2つの値は独立している。PKG の version を LOB の `versionNumber` に機械的にコピーしてはならない。

```yaml
Detection:
  IgnoreAppVersion: true
  PrimaryBundleId: com.microsoft.globalsecureaccess.client
  IncludedApps:
    - BundleId: com.microsoft.globalsecureaccess.client
      BundleVersion: 1.2.3
```

| Manifest の値 | 動作 |
|---|---|
| 省略 | 既存どおり `IncludedApps[0]` が primary。既存の input hash も不変。 |
| 指定し、一致が1件 | 一致した entry が primary となり、Graph payload の先頭へ移動する。 |
| 指定し、一致が0件または複数件 | Graph mutation 前に validation error。 |

マッチは完全一致、またはセグメント境界の前置一致とする。つまり `entry.BundleId == PrimaryBundleId`
または `entry.BundleId` が `PrimaryBundleId + "."` で始まることを、Ordinal・大文字小文字区別で確認する。
短く無関係な prefix が別 application を選択しないようにする。

追加の validation 規則:

- `IncludedApps` は1〜500件で、BundleId は Ordinal・大文字小文字区別で重複不可。
- `PrimaryBundleId` が空文字または空白だけなら fail。
- `Platform: windows` の entry に `PrimaryBundleId` を指定できない。
- `AppType: lob` では全ての included app に空でない `BundleBuildVersion` が必要。
- `IgnoreAppVersion` とは独立する。`PrimaryBundleId` は application の選択、`IgnoreAppVersion` は
  Graph version detection の制御を行う。
- 同梱 updater は `IncludedApps` に書かないことで除外する。除外リスト field や組み込み updater
  denylist は持たない。Microsoft の guidance でも、PKG がインストールする application のみを
  `includedApps` に列挙することが求められている。

## Hash 互換性と CLI version

- `Detection.PrimaryBundleId` は既定値なしの nullable field。canonical manifest JSON は null property
  を省略するため、field を省略した既存 manifest の `manifestHash` / `inputHash` は byte 単位で不変。
- `BundleBuildVersion` も additive field とする。既存の PKG manifest では省略できるが、LOB manifest
  では必須。いずれかを指定すると `inputHash` が変わり、意図した repackage / re-upload が発生する。
- `SchemaVersion` は additive field のため `"1.0"` のままとする。
- `ManifestLoader` は未知 property を無視するため、plan/package/publish の全 job と手元の CLI は同じ
  pinned version を使う。旧 CLI と新 CLI を混在させると hash と payload が一致しなくなる。

## Static validation と PKG inspection の境界

`validate` は schema-only とする。manifest 構造、重複・件数上限、selector の意味論、platform/app type
制約、repository-relative path のみを検証し、source download、PKG checksum 計算、XAR inspection は行わない。
この機能では `filePath` source を追加しない。

`package` は source を download し、manifest 記載の SHA256 を検証してから PKG を inspection する。
`publish` は source を再 download しない。全 artifact を再 hash し、manifest と package metadata の両方と
比較し、Graph mutation 前に同じ artifact を再 inspection する。

## bounded XAR metadata inspection

Inspector は XAR header、圧縮 TOC、および TOC が指す heap entry を読む。TOC 内の
`Distribution` / `PackageInfo` XML entry 本体から `CFBundleIdentifier`、`CFBundleShortVersionString`、
存在する場合は `CFBundleVersion` を取得する。TOC の文字列検索だけでは不十分である。cpio payload の展開と
macOS `pkgutil` への依存は禁止する。

parser は fail-closed とし、上限を次のように固定する。

- compressed TOC: 16 MiB
- expanded TOC: 64 MiB
- 1つの metadata XML entry: 16 MiB
- bundle record: 4,096件
- XML depth: 64

header field、offset、length、heap entry は checked arithmetic と bounded read で処理する。切り詰め、
不正な offset、未知 compression、invalid UTF-8/XML、必要な metadata の欠落、BundleId 重複、XML の深さ・
サイズ・record 上限超過、DTD または外部 entity、cancellation は hard error とする。hard error は
`--force` で回避できない。

## Inspection diagnostic と確認

Inspector は検出した BundleId、`CFBundleShortVersionString`、任意の `CFBundleVersion`、source entry、
selected primary、diagnostic code を記録する。semantic warning は、例えば次に限定する。

- `PrimaryBundleId` を明示せず、複数 bundle が存在する。
- manifest に列挙した、または選択した bundle が artifact に存在しない。
- manifest の version と artifact の version が不一致(`BundleVersion`、LOB では `BundleBuildVersion`も含む)。

`IgnoreAppVersion` は Graph detection の動作を変更するが、artifact と manifest の不一致を inspection report
から隠さない。`--force` で承認できるのは semantic warning だけである。

| 実行環境 | 動作 |
|---|---|
| 対話 TTY | semantic warning をまとめて1回表示し、`[y/N]` で確認。拒否は non-zero exit。 |
| 非対話、`--force` なし | 安全側に倒して fail し、明示的に承認された `--force` を促す。 |
| `--force` | hard validation/checksum/inspection/tenant 検証が全て成功した場合だけ続行し、warning code と force 承認を記録。 |

`--force` は schema error、曖昧な selector、checksum/metadata mismatch、parser limit、壊れた archive、
tenant guard、その他の hard error を回避しない。`package` が warning 承認を metadata に記録しても、
`publish` はその flag を信頼せず、artifact を再 hash・再 inspection する。

## Artifact metadata と publish preflight

macOS の package metadata には、additive metadata schema version、package identity、input hash、content file、
content SHA256、正確な CLI version、inspector version、検出 bundle、selected primary、warning code、force
承認有無を記録する。source URL、access token、Authorization header、署名付き URL は保存しない。

batch publish では、次の preflight を全ての selected entry について完了してから、Graph の create、content
upload、PATCH、assignment を1件も実行しない。

1. static manifest validation と primary 選択
2. artifact の存在と安全な path 検証
3. 実際の SHA256 と manifest/package metadata の比較
4. bounded XAR の再 inspection と保存済み report との比較
5. semantic warning の承認
6. expected tenant の検証

1件でも hard error または未承認 warning があれば、batch 全体を fail とし Graph mutation は 0件にする。
古い、欠落した、改ざんされた、または解釈できない schema の inspection report は信頼しない。

## Graph payload mapping

selected primary は manifest の順序を変更せず、payload の先頭へ移動する。

| App type | selected primary の mapping | 残りの entry |
|---|---|---|
| `pkg` / `macOSPkgApp` | `BundleId` / `BundleVersion` から `includedApps[0]`、`primaryBundleId`、`primaryBundleVersion` を生成 | primary 以外の相対順序を維持 |
| `lob` / `macOSLobApp` | `BundleId` / `BundleVersion` / `BundleBuildVersion` から `childApps[0]`、top-level `bundleId`、`buildNumber`、`versionNumber` を生成 | 各 `childApps` entry に自身の3 fieldをmapping |

LOB の top-level `bundleId` は必ず selected primary の BundleId とする。mapping は Graph contract test と
v1.0 resource への read-back test で検証する。PKG は beta resource と PKG 専用 field を使用する。

## CI と E2E の受入条件

- GitHub Actions と Azure Pipelines の全 job は、同一の明示的に pinned された CLI version を使用する。
- package と inspection metadata は artifact として job/stage 間で引き渡し、publish が別 source を暗黙に
  download しない。
- Windows と Ubuntu で deterministic XAR fixture を使い、exact/prefix/zero/multiple 選択、version mismatch、
  duplicate record、truncation、invalid XML、limit violation、TTY/non-TTY、`--force` の適用範囲を検証する。
- fake Graph contract test で PKG/LOB の create/update payload、LOB top-level `bundleId`、`buildNumber`、
  `versionNumber`、child app 順序を検証する。
- protected manual E2E environment は expected tenant と disposable な test app/package を使う。create、update、
  idempotent rerun、warning refusal、承認済み force、改ざん artifact、tenant guard、artifact handoff、LOB
  payload read-back を含める。
- 管理対象 macOS test device が利用できる場合は、install reporting を待って selected primary が検出に使われる
  ことまで確認する。cleanup は test package、app、assignment、content、device-side test state に限定し、production
  resource を対象にしない。
- `dotnet build`、`dotnet test`、`git diff --check`、および該当する protected E2E が全て成功するまで受入完了としない。

## ドキュメントとサンプルの更新

- `doc/00-overview.md` §6.21 に判断と transaction boundary を記録する。
- `doc/01-manifest-schema.md` に `PrimaryBundleId`、`BundleBuildVersion`、上限、mapping、static/package/publish
  inspection の境界を記録する。
- `doc/02-dotnet-architecture.md` に inspector、metadata、Graph mapping、実装 stack を定義する。
- Global Secure Access sample は `com.microsoft.globalsecureaccess.client` のような完全な primary を使う。複数の
  listed bundle に一致する広すぎる prefix を有効な sample にしてはならない。

## 対象外

- 既知 updater の組み込み denylist、自動 filter、manifest 自動生成。
- 暗黙の filter。除外は常に `IncludedApps` から entry を省略して行う。
- manifest file 自体の並べ替え。変えるのは Graph payload の順序だけ。
- cpio payload の展開、disk 上の検証、`pkgutil` への依存。
- この機能による `filePath` source の追加。
- CI への無条件 `--force`。force は明示的な運用承認を必要とする。
- 実装は上記 stack の #114、#115、#116 で提供する。
