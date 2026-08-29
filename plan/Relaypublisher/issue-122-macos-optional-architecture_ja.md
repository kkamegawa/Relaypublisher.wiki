# Issue #122: macOS の Architecture を任意化(既定値 universal)

[English](plan/Relaypublisher/issue-122-macos-optional-architecture)

## Tracking

- 親 issue: [#122](https://github.com/kkamegawa/Relaypublisher/issues/122)
- サブ issue: [#123](https://github.com/kkamegawa/Relaypublisher/issues/123)(validation/resolver)、
  [#124](https://github.com/kkamegawa/Relaypublisher/issues/124)(staging/packaging/publish 配線)、
  [#125](https://github.com/kkamegawa/Relaypublisher/issues/125)(ドキュメント)
- リポジトリ設計正本: `doc/issues/issue-023-macos-optional-architecture.md`(#125 で追加)、
  `doc/00-overview.md` §3.2/§6.1、`doc/01-manifest-schema.md` §5.3/§5.3.1/§5.7

3 つのサブ issue はすべて、同一の feature branch(`feature/122-macos-optional-architecture`、
base は `feature/116-ci-e2e-integration`)に対する非 stacked の通常 PR として着地させる。

## Goal

Intune の macOS app リソース(`macOSPkgApp` / `macOSLobApp`)には architecture を表す Graph プロパティが
存在せず、`MacOsAppPayloadMapper` は `Architecture` を一切参照しない。それにもかかわらず macOS の
manifest entry すべてに `Architecture` を必須とするのは、Intune 側に何の効果もない負担である。この変更は
`Platform: macos` の app entry で `Architecture` を省略可能にする。`Platform: windows` は変更せず、
`Architecture` は引き続き Graph `allowedArchitectures` にマッピングされる。

## Manifest contract

```yaml
Apps:
  - Platform: macos
    # Architecture は省略可。省略時の実効値は universal。
    InstallerType: pkg
    AppType: pkg
    DisplayName: Contoso Tool [macOS]
```

| Platform | `Architecture` | 判定 |
|---|---|---|
| `windows` | 省略 | fail(現状どおり) |
| `windows` | `x64` / `arm64` | ok(現状どおり) |
| `windows` | `universal` | fail |
| `macos` | 省略 | ok — 実効値 `universal` |
| `macos` | `x64` / `arm64` / `universal` | ok |
| `macos` | `""` / 空白のみ | fail — 省略扱いにしない |

対象は `AppType: pkg` / `lob` の両方。architecture はこの codebase では `AppType` ではなく
`Platform` 単位の概念であるため。

## 実効値の解決

`IntuneLobPublisher.Core.Manifests.AppArchitecture.Resolve(AppManifest)` という単一の resolver だけが
「macOS で省略」を `"universal"` に変換する。下流のすべての消費箇所(app identity、staging ディレクトリ名、
management metadata、package metadata、publish 結果 JSON)は raw の manifest field ではなくこの resolver
経由で値を読む。resolver は load 時には適用されず、その結果を loaded manifest model に書き戻すことはない。

## Hash 互換性

- `AppManifest.Architecture` は `string?` のまま、loader のどこにも既定値を代入しない。canonical JSON は
  null property を落とすため、すでに `Architecture`(`x64`/`arm64`)を宣言している既存 macOS manifest の
  `manifestHash` / `inputHash` は byte 単位で不変。
- 実効値を model に書き戻さないため、省略と明示 `Architecture: universal` は実効 identity は同じだが
  hash は**異なる**。両者を切り替えると 1 回だけ再 package / 再 upload が発生する(macOS package は
  最大 8 GB)。
- `SchemaVersion` は `"1.0"` のまま。
- `ManifestLoader` は未知 property を無視するため、省略形を使う manifest はこの resolver を実装した CLI
  version で実行する必要がある。同一 repository で新旧 CLI を混在させると identity / hash が食い違う
  可能性がある。

## Validation の変更

- `Architecture`: `windows` では必須 + `["x64", "arm64"]` allow-list(現状どおり)。`macos` では null 許容 +
  `["x64", "arm64", "universal"]` allow-list。
- `Requirements.Architecture` は `Platform: macos` で**禁止**になる(従来の「任意」から変更)。これは
  意図的な validation の厳格化であり(このプロジェクトはまだ初期開発段階であるため `AGENTS.md` に基づき
  後方互換 shim は追加しない)、既存の「app-level Architecture と一致必須」rule は明示的に
  `Platform: windows` に限定し、新しい禁止 rule と二重にエラーが出ないようにする。
- repository 全体の identity 一意性 lint(`ManifestSetValidator`)は実効 architecture を使うため、
  macOS の 2 entry がともに `Architecture` を省略している場合(あるいは片方が省略・片方が
  `Architecture: universal` 明示の場合)も重複 identity として検出される。

## 既存 app からの移行(運用上の注意、コード変更なし)

publish 済みの macOS app の manifest から `Architecture: arm64` を削除すると、identity が `universal` に
変わる。既存の app 解決ルールでそのまま説明できる。

1. `notes` の management metadata 照合は architecture が一致しなくなるため外れる。
2. `DisplayName` を変えていなければ `DisplayName` fallback が一致し、既存 app を adopt して `notes` を
   書き戻す — 同じ Intune app と assignment が維持される。
3. staging ディレクトリが変わり(`macos-arm64` → `macos-universal`)、`inputHash` も変わるため、
   1 回だけ再 package / 再 upload が発生する。
4. 同時に `DisplayName` も変えると fallback 照合が外れ、`doc/06-troubleshooting.md` に既出の identity
   drift と同じ形で新規 Intune app が作られる。

## Scope boundaries

- `Platform: windows` の architecture 挙動は変更せず、`universal` も受け付けない。
- pkg 実体から architecture を自動判定しない。
- 既存 publish 済み macOS app の自動移行ツールは提供しない — 上記の手動手順が正規の経路。
- `samples/manifests/**/*.yaml` は変更しない — 既存 sample は引き続き `Architecture` を明示する。
- `macOSDmgApp` など未対応の Graph app type は対象外。
