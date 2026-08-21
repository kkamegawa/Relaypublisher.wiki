# Issue #99: Intune アプリカテゴリ対応

[English](plan/Relaypublisher/issue-99-intune-app-categories)

## Tracking

- Parent issue: #99
- リポジトリ設計正本: `doc/issues/issue-021-intune-app-categories.md`

## Goal

manifest の各 app entry に指定したカテゴリを、生成される Intune app に反映できるようにする。
Microsoft Graph ではカテゴリは `mobileApp.categories` relationship として公開され、実体は
`mobileAppCategory` である。本ツールが管理するのは既存カテゴリと app の関連だけであり、tenant-wide な
カテゴリのライフサイクルは対象外とする。

## 確定仕様

### Manifest の範囲と同期

`Categories` は `Apps[]` 配下の optional list とする。

```yaml
Apps:
  - Platform: windows
    Architecture: x64
    Categories:
      - Business Apps
      - Productivity
```

- `Categories` 省略時は現在の relationship を保持する。
- `Categories: []` は app のカテゴリ relationship をすべて解除する。
- 1件以上の場合は指定集合へ完全同期する。
- 名前は tenant 内の既存カテゴリを大小文字無視の完全一致で解決する。
- 不存在または複数一致は、その app の最初の write 前に失敗させる。
- カテゴリの作成、名前変更、削除、manifest への category ID 保存は対象外とする。

既存の manifest 全体を対象とする `inputHash` 契約は変更しない。そのためカテゴリだけの変更でも再package / content
再upload が発生し得る。content hash と management hash の分離は別設計とする。

### Graph 操作

カテゴリ client は次の操作を使用する。

- tenant catalog: `GET /deviceAppManagement/mobileAppCategories`
- app の現在値: `GET /deviceAppManagement/mobileApps/{mobileAppId}/categories`
- 既存カテゴリの追加: `POST /deviceAppManagement/mobileApps/{mobileAppId}/categories/$ref` と `@odata.id` body
- relationship の解除: `DELETE /deviceAppManagement/mobileApps/{mobileAppId}/categories/{categoryId}/$ref`

tenant catalog はページング取得し、1回の publish command 内で cache する。名前解決は app create/update より前に行う。
既存 Graph pipeline の retry、`Retry-After`、tenant guard、request-id logging、secret masking を共用する。

API version は既存 publisher と同じにする。

- Windows Win32 / macOS LOB: v1.0
- macOS PKG: beta

カテゴリ専用 Learn ページには既存カテゴリの `$ref` 例がないため、Microsoft Graph の OData relationship 規約で実装し、
disposable tenant による追加・解除・再実行の E2E を必須とする。

## 実装設計

`IntuneLobPublisher.Core/Publishing/Categories` に次を追加する。

- category DTO と nullable manifest model 対応
- `CategoryPlan` / `CategoryPlanEntry` と `Add` / `Keep` / `Remove`
- tenant/app 一覧と `$ref` add/remove を行う Graph client
- 名前解決、完全同期 planner、apply service、dry-run formatter

カテゴリは relationship なので、`Win32LobAppPayload` と macOS app payload は変更しない。

publish の順序は次のとおりとする。

1. app resolution と downgrade guard
2. カテゴリ名の解決と plan 作成（app の最初の write 前）
3. app create/update
4. content publish
5. カテゴリ追加を先に適用し、その後に解除
6. assignment 同期

dry-run は write なしで category plan を表示し、新規 app は `(new app)` を placeholder とする。部分失敗後は次回実行時に
Graph の現在値から再計算して収束させる。

## Validation とテスト

- Graph 接続なしの local validation で空文字、前後空白、大小文字無視の重複を拒否する。
- 省略と空配列、paging、単一 / 不存在 / 曖昧な解決、add/keep/remove、v1.0/beta、`$ref` payload、retry、publish order を unit test する。
- dry-run が Graph write を行わないことを検証する。
- manifest-wide input hash の現行挙動を固定する。
- disposable tenant で追加、relationship 解除、冪等な再実行を確認する。
- `dotnet build` と `dotnet test` を完了条件とする。

## 対象外

- tenant-wide category CRUD
- manifest portability key としての category ID
- content hash の再設計
- CI workflow topology / permission の変更
