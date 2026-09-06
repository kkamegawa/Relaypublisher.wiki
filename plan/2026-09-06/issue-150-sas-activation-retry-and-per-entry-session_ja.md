# Issue #150: SAS 認証 403 の回復と manifest エントリ単位の Graph セッション

[English](issue-150-sas-activation-retry-and-per-entry-session)

## 追跡情報

- Issue: [Issue #150](https://github.com/kkamegawa/Relaypublisher/issues/150)
- ブランチ: `fix/150-sas-activation-retry-and-per-entry-session`
- Pull request: [PR #151](https://github.com/kkamegawa/Relaypublisher/pull/151)

## 目的

本番で発生した特定の障害 — 複数 manifest を含む実行が、後続パッケージの blob アップロードで
`Azure.RequestFailedException`(403 `AuthenticationFailed`)により落ちる — を、証拠が裏付けない原因を
断定せずに回復させる。あわせて、この種の失敗が今後も result file を書く前にプロセスを即死させることが
ないようにする。別件として、ユーザーの明示的な指示により `publish` の Graph セッション寿命を
manifest エントリ単位に再構成する。

## 本番での障害

```
12:57:23  Created app 96d6b98d... windows-arm64
12:57:53  Published Microsoft.GlobalSecureAccess windows-arm64 (content: Uploaded)
12:57:54  Created app 9aa9cb9b... windows-x64
12:57:56  Unhandled exception: Azure.RequestFailedException
          Status: 403  ErrorCode: AuthenticationFailed
          AuthenticationErrorDetail: SAS identifier cannot be found for specified signed identifier
          at AzureStorageBlockBlobUploader.UploadAsync ... (StageBlockAsync)
```

`validate` と `publish --dry-run` はどちらも blob アップロードを行わないため、この経路に到達しない。

## 原因: 未確定

ログには SAS の取得時刻も有効期限も残っていないため、SAS の**期限切れ**はこの証拠だけでは確認も否定も
できない。`SAS identifier cannot be found for specified signed identifier` は、SAS の `si=`(signed
identifier)が指す stored access policy がリクエスト時点で見つからなかったことを意味するが、それだけ
では「まだ反映されていない」のか「失効・ローテートされた」のかを区別できない。

**最有力仮説**: stored access policy の伝播遅延。Intune の `mobileAppContentFile` に対する
`azureStorageUri` はこのようなポリシーに紐づく service SAS であり、Azure Storage は stored access
policy の作成・更新が反映されるまで最大 30 秒程度かかりうると明記している
([Define a stored access policy](https://learn.microsoft.com/rest/api/storageservices/define-stored-access-policy#create-or-modify-a-stored-access-policy))。
その間、紐づく SAS へのリクエストはこの 403 で失敗しうる。

**第二の仮説**(排除できない): Intune 自身が、たとえば同一実行内の前のアップロード完了に伴って
ポリシーを失効・ローテートさせている可能性。HTTP レベルの症状はどちらでも同一になる。

どちらの仮説でも必要な対処 — document 化された伝播時間を上回るまで同一 SAS で再送し、それでも収束
しなければ renew する — は同じであるため、本 issue はどちらが正しいかを確定させずに進める。本 issue が
追加する診断ログ(段階・試行回数・経過時間・SAS 有効期限までの残秒・renewal 回数・Azure Storage の
`x-ms-request-id`)は、次回発生時にこれを確定させるためのものである。

## 回復と合わせて修正した確定バグ

1. `Azure.RequestFailedException` は `PublisherException` ではないため、
   `PublishCommand.PublishEntriesAsync` の全 catch、`publish` action、`Program` のすべてをすり抜けて
   いた — ループの唯一の result file 書き込み地点に到達する前にプロセスが死に、
   doc/00-overview.md 6.10 の「1 件の失敗はバッチを止めない」規約も効いていなかった。
2. `AzureStorageBlockBlobUploader` は送信で読み取り位置が進む `MemoryStream` から各ブロックを送信して
   いた。同じインスタンスを再送に使うと空または部分的なブロックを送ることになる。
3. `IsRecoverableUncommittedUploadState` は Graph の失敗/エラー状態しか許可していなかった。
   `azureStorageUriRequestSuccess` または `azureStorageUriRenewalSuccess` のまま残った file
   — まさに「SAS を取得した」から「blob アップロードが完了した」の間で中断した実行が残す状態 — は
   復旧不能として拒否され、再実行しても新しいリトライ処理にすら到達できなかった。

## 回復の設計(`AzureStorageBlockBlobUploader`)

`StageBlockAsync` または `CommitBlockListAsync` が 403 を返した場合:

- **まず分類する。** `Status == 403 && ErrorCode == "AuthenticationFailed"` のときだけ回復処理に入る。
  それ以外(404 `BlobNotFound`、400 `InvalidBlockList` など)は即座に変換して throw し、リトライしない。
- **SAS の残り有効期限で経路を分岐する。** 期限切れ、または `RenewalSafetyMargin` 以内に接近している
  場合は同一 SAS での待機を飛ばして直接 renewal に進む。それ以外は同一 SAS での回復から始める。
- **Phase A — 同一 SAS。** `SasActivationRetryDelay` 待って再送する。これを、待機中に SAS が renewal
  margin に入るか、`SasActivationSameSasWindow`(既定 45 秒。document 化された約 30 秒の伝播時間を
  意図的に上回る)が経過するまで繰り返す。
- **Phase B — renew。** `renewUpload` を呼んで新しい SAS を取得し、その SAS で Phase A を最初から
  やり直す — ポリシー自体を再作成する renewal であれば、最初の試行と同じ伝播待ちが必要になるため。
  `SasActivationMaxRenewals`(既定 1)で制限し、既存の期限接近時の予防的 renewal
  (`RenewIfNeededAsync`)とはカウンタを共有**しない**。
- **1 回の stage/commit 呼び出しにつき 1 つの deadline。** `SasActivationTimeout`(既定 5 分)は
  その 1 回の呼び出しの回復全体を区切るものであり、アップロード全体を区切るものではなく、renewal で
  Phase A をやり直しても延長されない。呼び出し元のトークンにリンクした `CancellationTokenSource` で
  強制するため、実行中の `renewUpload` や SDK 呼び出しも実際にキャンセルできる(次のループ判定を
  待つだけではない)。
- **2 種類のキャンセルを区別する。** 回復専用のリンクされたトークンによる timeout は
  `ContentUploadRejectedException`(そのエントリだけを失敗にする)に変換する。呼び出し元自身の
  トークンのキャンセルはそのまま `OperationCanceledException` として伝播させる(あらゆる
  キャンセルと同様、バッチ全体を中断する)。
- **元の例外は保持しない。** `ContentUploadRejectedException` は `Status` / `ErrorCode` /
  `AuthenticationErrorDetail` / Storage の `x-ms-request-id` だけをコピーする。元の
  `RequestFailedException` を inner exception として保持しないため、「署名付き URL をログに出さない」
  (AGENTS.md)という規約が、将来の Azure SDK バージョンの `Message` や `ToString()` の実装に依存
  しなくなる。

## 中断アップロードからの復旧(`MobileAppContentUploadOrchestrator`)

`IsRecoverableUncommittedUploadState` に `azureStorageUriRequestSuccess` /
`azureStorageUriRenewalSuccess` を追加した。既存の安全条件はすべて維持する: content version が
ちょうど 1 件、未 commit file がちょうど 1 件、その `name`/`size`/`sizeEncrypted` が現在のパッケージと
一致すること。file・version・app の自動削除・再作成は一切行わない。

この追加は doc/00-overview.md 6.9 の直列実行の要求(GitHub Actions の `concurrency` グループ、または
Azure Pipelines の Exclusive Lock check)に依存する。この 2 つの「成功」状態は、*別の、まだ実行中の*
アップロードでも Graph から見て全く同じに見えるため — `uploadState` だけでは「中断済み」と
「実行中」を区別できない。この復旧に頼る前に、対象 Pipeline の publish stage が実際にそのロックで
保護されていることを確認すること。設計書にそう書いてあるというだけでは不十分。

## `PublishCommand`: result file の単一書き込み地点

`PublishEntriesAsync` は、各 catch にあった `WriteResultFileAsync` 呼び出しをすべて削除し、ループの
後の 1 つの `finally` に統合した。`CancellationToken.None` を使うため、キャンセルされた実行でも
完了した分は記録される。ループが認識しない型の例外は、バッチを中断する前にそのエントリの失敗として
記録されるようになった(以前は捕捉されずに漏れていた)。呼び出し元自身のトークンによる
`OperationCanceledException` はこの catch から除外されるため、キャンセルはそのままキャンセルとして
伝播する。

## manifest エントリ単位の Graph セッション(指示による構造変更であり、403 の対策ではない)

`PublishComposition`(Graph の `HttpClient` とその上に構築されるすべてのクライアント・サービス)を、
新しい `IPublishSession` 経由で manifest エントリごとに新規作成し、次のエントリに進む前に破棄する
ようにした。これは上記の 403 を直したものでは**ない** — blob アップロードはそもそも Graph の
`HttpClient` を使っておらず、各 manifest エントリの content upload は既にすべて直列だった。ユーザーが
明示的に指示したための構造変更である。

`TokenCredential`(`DefaultAzureCredential`)は意図的に実行全体で**共有**し、エントリごとには
作り直さない: インスタンスごとに資格情報チェーンを再解決するため、`AZURE_TOKEN_CREDENTIALS`
未設定時(doc/00-overview.md 6.19)にエントリ間で別の ID に静かにドリフトしうる — 同一テナント内
なので `--expected-tenant` では検出できない。代わりに受け入れる代償: `GraphAuthenticationHandler`
のトークンキャッシュはセッションごとになるため、ID ログ行
(`Acquired Graph token for identity appid=... idtyp=... roles=...`)と `--expected-tenant` の検証は、
実行につき 1 回ではなく manifest エントリごとに 1 回走るようになる。

## Intune / Azure Storage に関する知見(この計画より寿命が長い)

Graph の LOB app content upload 契約に関する一般的な事実であり、この issue が close され、この計画が
歴史的な記録になった後も残す価値がある。

- **SAS の正体。** すべての `mobileAppContentFile` の `azureStorageUri` は、自己完結した SAS ではなく、
  `si=` クエリパラメータが Storage 側の *stored access policy* を指す *service SAS* である。これが
  「signed identifier が見つからない」という失敗の形になる理由 — シグネチャの不一致や期限切れの
  メッセージにはならない — であり、SAS 自身の署名は完全に有効なまま、依存先のポリシーがまだ(あるいは
  もう)存在しない、という状態になりうる。
- **403 の読み方。** `403 AuthenticationFailed` はこのシナリオ専用ではない — 期限切れの SAS、
  clock skew、シグネチャの不一致もすべて同じ HTTP status と error code を返す
  ([Troubleshoot 403 errors in Azure Blob Storage](https://learn.microsoft.com/troubleshoot/azure/azure-storage/blobs/authentication/storage-troubleshoot-403-errors))。
  絞り込みの手がかりはレスポンス本文の `AuthenticationErrorDetail` 要素である:
  「SAS identifier cannot be found for specified signed identifier」は、SAS の署名ではなく *ポリシー*
  が原因であることを specifically 意味する。伝播遅延と決めつける前に、呼び出し時刻に対する SAS 自身の
  `se=`(有効期限)を確認すること — 本リポジトリのログ(`AzureStorageBlockBlobUploader`)は、まさに
  これを事後に確認できるよう、再試行のたびに有効期限までの残秒を記録するようにした。
- **`renewUpload` の 2 つの役割。** 同じ Graph action が、本リポジトリのリトライロジックが混同しては
  ならない 2 つの異なる目的に使われる: 期限切れ間近の SAS の更新(既存の予防的用途)と、この 403 から
  回復する際に使うと裏側の stored access policy 自体を再作成しうる用途(Microsoft Learn からはどちら
  とも断定できない)。もし後者なら、繰り返し呼んでも助けにならない — 呼ぶたびに同じ約 30 秒の伝播待ちを
  再度発生させうる。そのため回復処理は `renewUpload` を、403 への最初の応答としてではなく、同一 SAS
  での待機の後ろに置いた、回数を制限した最終手段として扱う。
- **`uploadState` と安全な復旧。** `mobileAppContentFile.uploadState` は Graph が呼び出し元に最後に
  伝えた内容を報告するだけであり、その後実際にアップロードが成功したか、失敗したか、中断されたかは
  何も語らない。`notPublished` の app の唯一の未 commit file を再開する際:

  | `uploadState` | renew して再送して安全か? |
  |---|---|
  | `azureStorageUriRequestFailed`、`azureStorageUriRenewalFailed`、`commitFileFailed`、`error` | はい — Graph 自身が失敗を報告している。 |
  | `azureStorageUriRequestSuccess`、`azureStorageUriRenewalSuccess` | はい、ただし**publish が直列化されている場合に限る**(下記参照) — そうでなければ別の、まだ実行中のアップロードかもしれない。 |
  | `commitFileSuccess`、pending / timed out / 未知の状態 | いいえ — 触らず fail closed する。本リポジトリは content version や file を自動削除しない。 |

  中段が本 issue で追加した行である。これが安全なのは、doc/00-overview.md §6.9 が既に publish を
  1 インスタンスだけ実行するよう要求している(GitHub Actions の `concurrency` グループ、または
  Azure Pipelines の Exclusive Lock check)からに限る — 新しい環境でこの復旧経路を信頼する前に、
  対象 Pipeline でそのロックが実際に設定されていることを確認すること。ドキュメントに書いてあるという
  だけでは不十分。

## 検証

- `dotnet build IntuneLobPublisher.slnx` と
  `dotnet test tests/IntuneLobPublisher.Core.Tests/IntuneLobPublisher.Core.Tests.csproj` — 719 件成功、
  0 件失敗(38 件は環境依存でスキップ、今回の変更とは無関係)。
- 追加したユニットテスト: renewal なしでの同一 SAS 再送成功、再送ブロック本文が最初の試行とバイト単位で
  一致すること、同一 SAS window 超過後にちょうど 1 回 renewal し以降は renewed URI を使うこと、
  renewal 上限超過時に速やかに(ライブロックせず)失敗すること、期限接近時と待機中の期限突入時のいずれも
  無駄になる SAS へのリトライではなく renewal への切り替え/即時 renewal になること、アップロード
  途中の予防的 renewal がその後の回復用 renewal 予算を消費しないこと、非認証系の
  `RequestFailedException`(404)はリトライされないこと、commit-list 呼び出しにも同じ 403 回復が
  効くこと、呼び出し元のキャンセルは `OperationCanceledException` として伝播し回復自体の deadline は
  `ContentUploadRejectedException` になること、例外の `Message`・`ToString()`・ログ出力のいずれにも
  SAS URI や `sig=`/`si=` が現れないこと、新しい 2 つの upload state からの中断アップロード復旧、
  成功・中断・継続失敗の各経路でのセッション create/dispose 回数(3 件バッチ「成功→アップロード
  失敗→成功」で正しく記録・終了コードになることを含む)。
- 本 issue の元になった本番 app に対する実機再実行の前に: その時点のリモート状態
  (content version 数、file 数、`uploadState`、`name`/`size`/`sizeEncrypted`)を読み取り、復旧の
  安全条件を満たすことを確認し、対象 Pipeline の publish stage が実際に Exclusive Lock で保護されて
  いることを確認する。
- 実機で順に: 中断していた app の復旧実行、両方のエントリが実際にアップロードされる実行
  (skip 経路だけでなくリトライ経路自体が実行されることを確認するため)、その後の両方とも変更なしと
  報告される冪等な再実行。この 3 回すべてで `--result-file` が漏れなく出力されること。

## 対象外

CLI オプション、標準出力の書式、終了コード、`--result-file` の JSON 形状の変更は含まない。2 つの
原因仮説のどちらが正しいかの確定は、新しい診断ログを伴う次回の本番発生まで明示的に先送りする —
判明したら doc/adr.md の 2026-09-06 エントリを更新すること。
