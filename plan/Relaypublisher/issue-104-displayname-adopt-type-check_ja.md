# Issue #104: DisplayName-adopt の Graph 型チェック

[English](plan/Relaypublisher/issue-104-displayname-adopt-type-check)

## Tracking

- Parent issue: #104
- Draft PR: #108
- リポジトリ設計正本: `doc/issues/issue-022-displayname-adopt-type-check.md`
- #103(win32LobApp `setupFilePath` 欠落修正)のレビューで発見

## Goal

`IntuneAppResolver` の DisplayName フォールバック(`notes` にメタデータが無いアプリを displayName
完全一致で adopt する経路)は、現状 displayName のみで一致判定している。同名の別種アプリ(例:
`winGetApp`、または Windows アプリと同じ displayName を持つ macOS アプリ)が存在すると、静かに
adopt されてしまい、不一致は後で `microsoft.graph.win32LobApp` へのキャスト時に意味の分かりにくい
400 として初めて表面化する。破壊的な書き込みは発生しない(フェイルセーフ)が、誤解を招くエラーになる。

## Design

- `mobileApps` はポリモーフィックな Graph コレクションであり、`@odata.type` は `$select` の指定に
  関わらず一覧応答に常に含まれる(他の Intune ポリモーフィック一覧エンドポイントの Microsoft Learn
  サンプルで確認済み)。念のため `$select` にも明示的に追加する。
- `IntuneAppSummary`(`src/IntuneLobPublisher.Core/Publishing/IIntuneAppDirectory.cs`)に `ODataType`
  を追加し、`GraphIntuneAppDirectory` 内部の `MobileAppEntry` DTO でパースする。
- `IPlatformAppPublisher` に `ExpectedODataType(AppManifest app)` を追加する。
  - `WindowsAppPublisher` は既存の `"#microsoft.graph.win32LobApp"` 定数を返す。
  - `MacOsAppPublisher` は既存の `MacOsAppPayloadMapper.ResolveTarget(app).ODataType`
    (pkg/lob 判定済み)をそのまま再利用する。
- 期待する型を `IntuneAppResolver.ResolveAsync` に渡し、DisplayName フォールバック候補をこの型で
  フィルタしてから曖昧判定・adopt 判定を行う。型不一致(または欠落)のアプリは候補集合から
  **除外**する(優先度を下げるだけでなく、無関係な "ambiguous match" のノイズにもしない)。
- `notes` メタデータによる解決には影響しない。`ManagementMetadata` が既に `Platform`/`Architecture`
  を保持しており、そちらでは権威ある識別子として機能している。

## Verification

- `GraphIntuneAppDirectoryTests`: `@odata.type` が `IntuneAppSummary.ODataType` に正しくパースされる。
- `IntuneAppResolverTests`: DisplayName が一致しても `ODataType` が不一致なら `NotFound`。一致(または
  型情報を返せない directory 実装向けの `null`)なら従来どおり adopt される。
- `dotnet build` / `dotnet test`。

## Scope boundaries

- `notes` メタデータによる解決ロジックには影響しない。
- 正しく解決された後の挙動(create/update/content upload)には影響しない。
