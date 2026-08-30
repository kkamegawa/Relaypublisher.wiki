# Issue #131: NuGet.org Trusted Publishing 移行

[English](issue-131-nuget-trusted-publishing)

## 追跡先

- 親 Issue: [Issue #131](https://github.com/kkamegawa/Relaypublisher/issues/131)
- Workflow: [Issue #132](https://github.com/kkamegawa/Relaypublisher/issues/132)
- ドキュメント: [Issue #133](https://github.com/kkamegawa/Relaypublisher/issues/133)
- Branch: `feature/131-nuget-trusted-publishing`
- Pull request title: `add: publish NuGet packages with Trusted Publishing`

## 目的

Relaypublisher の release 契約から、保存型の長期 nuget.org API key を廃止します。GitHub Actions は OIDC identity と `NuGet/login` を使い、`dotnet nuget push` の直前に短期 API key を取得します。GitHub の `release` Environment には NuGet profile 名だけを `NUGET_USER` として保存します。

GitHub Actions を nuget.org の唯一の自動 publish 経路とします。NuGet Trusted Publishing は現在 Azure Pipelines をサポートしていないため、Azure Pipelines の nuget.org release sample は削除します。Intune にアプリを publish する Azure Pipelines sample は維持します。

## 設計と実装

1. Workflow より先に設計正本を更新します。
   - Trusted Publishing を nuget.org の正規認証方式として定義します。
   - Azure Pipelines の nuget.org release sample を廃止する判断を ADR に記録します。
2. `.github/workflows/release-publish.yml` を更新します。
   - `release` Environment と既存の最小権限 job permissions を維持します。
   - `NuGet/login` v1.2.0 を commit `8d196754b4036150537f80ac539e15c2f1028841` に固定します。
   - Login action には `NUGET_USER` だけを渡します。
   - 一時的な `NUGET_API_KEY` output を `NUGET_TEMP_API_KEY` に map し、正確な package を push します。
   - V3 source、正確な package path、`--skip-duplicate` を維持します。
3. 英語・日本語の運用文書を同期して更新します。
   - NuGet Trusted Publishing policy と `NUGET_USER` の設定を記載します。
   - Action output の一時 key と保存型の長期 secret の違いを明記します。
4. `workflows/azure-pipelines/release-nuget-tool.yml` と該当文書節を削除し、Intune publish sample は維持します。
5. Azure Artifacts secrets、Environment 保護、GitHub OIDC subject を変更せず、GitHub の `release` Environment に `NUGET_USER` を追加します。

## NuGet policy の受入値

Production release の前に NuGet.org UI で次を再確認します。

| 項目 | 期待値 |
|---|---|
| Policy owner / profile user | `kkamegawa` |
| Repository owner | `kkamegawa` (GitHub ID `1450745`) |
| Repository | `Relaypublisher` (GitHub ID `1289044691`) |
| Workflow file | `release-publish.yml` |
| Environment | `release` |

## 検証

- 変更した YAML を parse し、すべての `uses:` が40桁 commit SHAに固定されていることを確認します。
- Workflow と release sample に `secrets.NUGET_API_KEY` が残っていないことを確認します。
- 削除した Azure Pipelines nuget.org release sample の文書参照が残っていないことを確認します。
- 英語・日本語の見出し、表、checklist が1対1で同期していることを確認します。
- `git diff --check` を実行します。
- Release build と test を実行します。
- Pull request CI と、Wiki の英語・日本語ページ、言語切替リンクの実表示を確認します。

## Merge 後の production 検証

Production publish は別途明示的に承認された操作として実行します。新しい version の draft release を publish し、GitHub Packages、Azure Artifacts、nuget.org を確認します。その後 workflow を再実行し、新しい OIDC 交換と `--skip-duplicate` の冪等性を検証します。長期 nuget.org API key が残っている場合は、publish 成功後に別途承認を得て revoke します。
