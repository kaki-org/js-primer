# AGENTS.md

`js-primer`（JavaScript 学習用リポジトリ）で作業するエージェント向けの実務ガイドです。

## 言語（デフォルト: 日本語）

- このリポジトリでは**日本語をデフォルト**とします。ユーザーへの応答、PR のタイトル・説明、
  コミットメッセージ、コードコメントは、特に指定がない限り日本語で記述してください。
- ユーザーが別の言語で明示的に依頼した場合は、その言語に従ってください。

## 概要

- サンプルコードを章ごと（`chapter1`〜`chapter29` など）に配置した学習用リポジトリです。
- 実際に「開発」対象となるのは次の 3 つです。
  - `nodecli` … Markdown→HTML 変換 CLI（`marked` / `node:util` の `parseArgs`、`node --test` でテスト）
  - `todoapp` … ブラウザ用 Todo アプリ（ES Modules、`node --test` でモデル等をテスト）
  - `ajaxapp` … GitHub ユーザー情報を取得するブラウザ用サンプル（外部 API を利用）
- CI（`.github/workflows/main.yml`）は `nodecli`・`todoapp`・`ajaxapp` で `npm install` → `npm test` を実行します。

## ブランチ運用

- ブランチは `main` から切り、PR も `main` に向けます。`develop` ブランチは使いません。
- `main` へマージすると、Release Drafter（`.github/workflows/release-drafter.yml`）がリリースを公開します。

## ツールチェーン（`.tool-versions` で固定）

- Node.js（`nodejs` 行、nvm で導入）と bun（`bun` 行）のバージョンは `.tool-versions` を正とします。
  Renovate が `.tool-versions` を更新するため、本ファイルにはバージョン番号を重複記載しません。
- Node.js は 24 系を維持します（本家 js-primer は `.node-version` で v26 系ですが、当リポジトリは追従しません）。
  CI（`.github/workflows/main.yml`）の `node-version: "24"` もこれに合わせています。

Cloud Agent 環境では `.cursor/install.sh` が `.tool-versions` を読んでこれらを導入し、ログインシェルの `PATH` に反映します。
ベースイメージには古い `node` が `PATH` 上で優先される場合があるため、`.bashrc` で pin しています。
新しいターミナルでは `node -v` / `bun -v` が `.tool-versions` の値と一致することを前提にしてください。

## セットアップ

依存の導入は冪等な install スクリプトで行います（Cloud Agent では起動時に自動実行）。

```bash
bash .cursor/install.sh
```

これは Node.js / bun を導入し、`nodecli`・`todoapp`（npm）、`chapter29`（`bun install --frozen-lockfile`）の依存をインストールします。
個別に導入する場合は次のとおりです。

```bash
cd nodecli && npm install
cd todoapp && npm install
cd chapter29 && bun install --frozen-lockfile
```

## テスト

CI と同じ内容です（変更に関係する側を実行してください）。

```bash
cd nodecli && npm test    # 2 件成功する想定
cd todoapp && npm test    # 14 件成功する想定
cd ajaxapp && npm test    # 8 件成功する想定（fetch はスタブし外部 API にはアクセスしない）
```

## ブラウザ用サンプルの配信

リポジトリのルートを静的配信し、`http://localhost:3000/<ディレクトリ>/index.html` で開きます
（`.vscode/launch.json` の想定と同じ構成）。Cloud Agent では `local-server` ターミナルが自動起動します。

```bash
npx --yes @js-primer/local-server --port 3000 .
```

例:

- Todo アプリ: <http://localhost:3000/todoapp/index.html>
- Ajax アプリ: <http://localhost:3000/ajaxapp/index.html>
- 各章: <http://localhost:3000/chapter15/index.html> など

## 注意点・既知の問題

- ファイル名の大文字小文字は Linux では区別されます。`import` とディスク上のファイル名を必ず一致させてください
  （過去に `TodoLIstView.js` と `TodoListView.js` の不一致で Todo アプリが 404 になっていました）。
- `nodecli` の CLI は `node main.js <ファイル>` で実行し、`--gfm` を付けると GFM が有効になります
  （例: `node main.js --gfm sample.md`）。CLI 部分はテスト対象外で、`md2html` のロジックは `nodecli` のテストでカバーされています。
- ブラウザ用サンプルの依存はリポジトリにコミットしません（`node_modules` は `.gitignore` 済み）。
  ロックファイルを不用意に書き換えないでください（`chapter29` は `--frozen-lockfile` を使用）。
