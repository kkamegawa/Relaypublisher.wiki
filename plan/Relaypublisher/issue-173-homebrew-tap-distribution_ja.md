# Issue #173: Homebrew tap による macOS 配布

[English](plan/Relaypublisher/issue-173-homebrew-tap-distribution)

## Tracking

- Parent issue: #173
- リポジトリ設計正本: `doc/issues/issue-173-homebrew-tap-distribution.md`、`doc/00-overview.md` §6.17、
  `doc/03-ci-github-actions.md` §12a、`doc/adr/ci-release.md`(2026-09-15)

## Goal

Apple silicon の macOS 利用者が、Homebrew で `relaypublisher` を導入・更新・削除できるようにする。
homebrew-core / homebrew-cask ではなくこのプロジェクトが持つ tap から配布し、バイナリはこのリポジトリの
GitHub Releases から直接取得させる。

## 決定事項

| 項目 | 決定 |
|---|---|
| tap の置き場所 | 別リポジトリ `kkamegawa/homebrew-tap`(`brew install kkamegawa/tap/relaypublisher`) |
| パッケージ種別 | Cask ではなく Formula |
| アーキテクチャ | Apple silicon(`osx-arm64`)のみ。Intel は `depends_on arch: :arm64` で拒否 |
| 対象 OS | macOS のみ。Linux は従来どおり `dotnet tool` |
| 配信対象 | stable release のみ |
| 更新方式 | `release-publish.yml` が tap に pull request を作り、tap CI 通過後に人がマージ |
| tap の資格情報 | tap にだけインストールした GitHub App |

## 根拠

- Homebrew は cask のダウンロードにだけ quarantine 属性を付け、formula には付けない。Homebrew 5.0 で
  `--no-quarantine` も廃止された。single-file app は Developer ID 署名・notarization をしていない(ad-hoc 署名のみ)ため、
  Gatekeeper にブロックされずに入れられるのは formula だけ。
- Apple silicon は署名が一切ない arm64 コードを実行しない。.NET 10 SDK は non-macOS host でも osx-arm64 の single-file に
  ad-hoc 署名する(dotnet/runtime#110417)。そのため release のビルドは ubuntu のまま変えず、署名は tap CI で毎回確認する。
- Homebrew 6.0 では第三者 tap を読み込む前に trust が必要(`brew tap kkamegawa/tap` の後に `brew trust --tap kkamegawa/tap`。
  `brew tap` に `--trust` オプションはない)。
- Homebrew 7.0 で第三者 tap の `post_install` が非推奨になったため、formula では使わない。
- Homebrew 7.0 で Intel macOS は Tier 3 に下がった(2027-09 にサポート終了)。arm64 のみという判断と整合する。
- tap をこのリポジトリの外に置くことで、利用者は tap URL を指定せずに済み、release のたびに main へ
  bot commit を入れる必要もない。

## 実装

### このリポジトリ

1. 設計を先に更新する。対象は `doc/00-overview.md` §6.17、`doc/03-ci-github-actions.md` §12a(tap job、secrets、
   GitHub App の準備、Gatekeeper の注記)、ADR のエントリと索引、`doc/issues/issue-173-...`、
   `doc/issues/issue-019` の対象外リストへの参照先追記。
2. `tools/New-HomebrewFormula.ps1`(PowerShell 7.3+):
   - 入力は `-Version`、`-Sha256SumsPath`、`-Repository`、`-OutputPath`。
   - `relaypublisher-<version>-osx-arm64.zip` の行を 1 行だけ選ぶ(`./` の有無は問わない)。
   - prerelease、不正な repository 名、checksum 行の欠落・重複・不正を拒否する。
   - BOM なし・LF の formula を書く。ダウンロード URL は引数から組み立て、直書きしない。
3. `tests/Tools/HomebrewFormula.Tests.ps1` を作り、`ci.yml` で `YamlCreate.Tests.ps1` と並べて実行する。
4. `release-publish.yml`:
   - `guard` が `stable` と `mac-archive` も output する。
   - 新しい `update-homebrew-tap` job を追加する。条件は `if: stable`、`environment: release`、`push-packages` とは独立。
   - この job は、archive と `SHA256SUMS.txt` がそれぞれちょうど 1 個添付されていることを確認し、正確な名前で
     download して archive のハッシュを検証する。
   - formula を生成し、`homebrew-tap` だけに絞った GitHub App token(contents / pull requests の write)を発行する。
   - tap の default branch から branch `relaypublisher-<version>` を作り直して force push し、open な pull request が
     なければ作る。default branch がすでにその version か、より新しい version を指していれば何もしない
     (ダウングレードの pull request を作らない)。
   - secrets は `HOMEBREW_TAP_APP_CLIENT_ID` と `HOMEBREW_TAP_APP_PRIVATE_KEY`。
5. 利用者向けドキュメントを更新する。対象は `README.md` / `README_ja.md`、`doc/05-operation.md` / `_ja` §0。
   内容は trust、install、upgrade、pin、uninstall、arm64 のみ・stable のみという制約、NuGet global tool との `PATH` 競合。

### tap リポジトリ(新規)

- `Formula/relaypublisher.rb`: 初版は v1.1.1 で生成する。
- `.github/workflows/tests.yml`: `brew tap-new` のテンプレートを基にし、`macos-26` で動かす。`brew test-bot` に加えて、
  インストールしたバイナリに対して `codesign --verify --strict` と `relaypublisher --version` を実行する。
- `README.md` / `README_ja.md`、`LICENSE`(MIT)、`SECURITY.md`。
- リポジトリ所有者の手作業:
  - リポジトリと GitHub App を作る。App の権限は Contents / Pull requests の read and write で、インストール先は tap のみ。
  - `release` environment に secrets を登録する。
  - default branch の ruleset で `test-bot` の check を必須にする(`brew test-bot` workflow の job 名。workflow 名では
    check が一致しない)。

## 検証

1. formula スクリプトのテストがローカルと CI の両方で通る。
2. tap の初回 pull request(v1.1.1)で、`brew test-bot`、`codesign --verify`、`relaypublisher --version` が通る。
3. 次の stable release で tap に pull request が作られ、その CI が通る。マージ後、Apple silicon の Mac で
   `brew tap kkamegawa/tap`、`brew trust --tap kkamegawa/tap`、`brew install relaypublisher` で導入した CLI が動き、
   `brew upgrade relaypublisher` も動く。
4. prerelease では tap job が skip される。
5. job を再実行しても pull request が 2 本目にならず、tap が固定している version より古い release ではダウングレードの
   pull request を作らない。
