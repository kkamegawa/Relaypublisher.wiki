# Issue #99: Intune アプリカテゴリ対応

[English](plan/Relaypublisher/issue-99-intune-app-categories)

## Tracking

- Parent issue: #99
- リポジトリ設計正本: `doc/issues/issue-021-intune-app-categories.md`

## Goal

manifest の各 app entry に指定した Microsoft Intune category を、生成される app に反映する。
Relaypublisher は tenant に既存の `mobileAppCategory` との relationship だけを管理し、category の作成、名前変更、
削除は対象外とする。

## Manifest 契約

`Categories` は各 `Apps[]` entry 配下の nullable optional list とする。

```yaml
Apps:
  - Platform: windows
    Architecture: x64
    Categories:
      - Business Apps
      - Productivity
```

| Manifest の値 | 動作 |
|---|---|
| 省略 | 既存の category relationship を保持し、category Graph call を行わない |
| `Categories: []` | category relationship をすべて解除する |
| 1 件以上 | 指定集合へ完全同期する |

- tenant の既存 category 名を `OrdinalIgnoreCase` の完全一致で解決する。
- 不存在または複数一致は、その app の最初の Graph write 前に失敗させる。
- local validation では空、空白のみ、前後空白、大小文字無視の重複を拒否する。
- trim、Unicode 正規化、件数上限、文字数上限は設けない。
- `validate` は Graph に接続しないため、tenant に存在するかは publish / dry-run preflight で確認する。
- additive optional field なので `SchemaVersion: "1.0"` を維持する。

`AppManifest.Categories` は初期値なしの `List<string>?` とする。canonical manifest JSON は null を省くため、
`Categories` を省略する既存 manifest の `manifestHash` / `inputHash` は byte 単位で不変となる。category だけの
変更でも manifest 全体の `inputHash` は変わるため、再package / content upload が発生し得る。`Categories` を
使い始めたら手元と CI の CLI version を揃える。古い CLI は field を無視するため、新旧 version を交互に使うと
hash が振動する。

## Graph 操作

- tenant catalog: `GET /deviceAppManagement/mobileAppCategories`
- app の現在値: `GET /deviceAppManagement/mobileApps/{mobileAppId}/categories`
- 既存 category の追加: `POST /deviceAppManagement/mobileApps/{mobileAppId}/categories/$ref`
- relationship だけの解除: `DELETE /deviceAppManagement/mobileApps/{mobileAppId}/categories/{categoryId}/$ref`

両方の list は `@odata.nextLink` に従い、path に埋め込む ID は escape する。POST body は次の形式とする。

```json
{
  "@odata.id": "<scheme>://<authority>/<version>/deviceAppManagement/mobileAppCategories/{categoryId}"
}
```

`@odata.id` は `GraphClientOptions.BaseAddress` の scheme + authority と、その request と同じ API version から
組み立てる。host と version は hardcode しない。

- Windows Win32 / macOS LOB は v1.0。
- macOS PKG は beta。
- 既存の authentication、tenant guard、retry、request-ID logging、secret masking を共用する。
- application permission は既存の `DeviceManagementApps.ReadWrite.All` のままとする。

`GraphRetryHandler` は 429/503 後に buffer 済み POST body を再送できる。重複 POST の失敗は response が
relationship の既存を明示する場合だけ成功とみなし、DELETE 再送の 404 は解除済みとして成功とみなす。その他の
4xx は失敗のままとする。service の response 形状が文書化されていないため、重複判定は
`CategoryRefResponseClassifier` に隔離する。

## Architecture と実行順序

`IntuneLobPublisher.Core/Publishing/Categories` に次を配置する。

- `IntuneAppCategory`、`CategoryPlan`、`CategoryPlanEntry`
- `Add`、`Keep`、`Remove` action
- tenant/app の paging Graph client と `$ref` 操作
- `CategoryNameResolver`、`CategoryPlanner`、`CategoryService`、`CategoryPlanFormatter`
- 重複 POST を限定的に判定する `CategoryRefResponseClassifier`

category は app create/update payload と management metadata `notes` には含めない。

publish の順序は次のとおりとする。

1. app resolution と downgrade guard
2. tenant category 名の解決と、既存 app では現在の relationship 取得・plan 作成を write 前に実行
3. app create/update
4. category の Add を先に、Remove を後に適用
5. content publish
6. assignment 同期

category relationship は app の存在だけに依存するため、最大数 GB の content upload より前に適用して失敗
window を小さくする。新規 app は preflight で名前だけを解決し、per-app GET は行わず、作成後に解決済み ID を
適用する。dry-run は read と deterministic plan 表示を行うが write せず、新規 app には `(new app)` を使う。

不存在・曖昧な名前と relationship 操作の失敗は `CategorySyncException` とし、その manifest entry だけを
失敗させる。tenant category catalog の 401/403 は `GraphAccessDeniedException` のまま batch を中断する。
部分適用後も次回実行時に Graph の現在値から再計算して収束させる。

`PublishReport` は category と assignment の plan callback を持ち、`PublishResult` は `CategoryPlan?` を持つ。
`PublishResultEntry` には末尾に optional `categoryOutcome` を 1 field だけ追加する。

| 値 | 意味 |
|---|---|
| `applied` | publish 完了かつ Add / Remove が 1 件以上 |
| `unchanged` | category 指定ありで publish 完了、relationship 差分なし |
| `not-requested` | `Categories` 省略で publish 完了 |
| null | dry-run、skip、または category 操作完了前の failure |

category ごとの詳細は console と log にだけ出す。

## Verification

- loader / validation test で省略、空、複数、invalid、重複を検証する。
- pinned hash test で `Categories` 未指定 manifest の既存 hash 不変を証明する。
- Graph test で両 list の paging、v1.0/beta path、ID escape、`@odata.id`、retry、冪等 response を検証する。
- planner/service test で単一、不存在、曖昧、Add/Keep/Remove、省略時 no-call、完全同期、再実行収束を検証する。
- orchestrator test で新規 / 既存 app の preflight、app write、category、content、assignment の順序を固定する。
- CLI/result test で app 単位 failure、identity-wide access denial、additive field、各 outcome を固定する。
- disposable tenant E2E で追加、解除、冪等な再実行を確認する。
- Release の `dotnet build` と `dotnet test` を成功させる。

## 対象外

- tenant-wide category CRUD と rename 追従
- portability key としての category ID
- content hash の再設計
- changed detection の referenced file 追加
- CI workflow topology、`manifest-list.json`、concurrency、permission の変更
