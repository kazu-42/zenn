# Agent instructions

このリポジトリは Zenn の記事と本をすべて管理する。構成とルールは README.md を参照。

- 応答と文書は日本語で書く。コミットメッセージは英語。
- 新しい記事や本を始めるときは、`planning/<articles|books>/<name>/` に research.md（出典 URL 付き）と outline.md を作ってから本文を書く。
- 技術的な事実は公式ドキュメントで確かめ、出典を残す。確かめた事実と推論は書き分ける。
- Zenn に同期されるのは `articles/`、`books/`、`images/` だけ。ここに置いたものは push した時点で公開されうる。
  - 新しく作るものは `published: false` から始める。
- 社内の情報や個人情報が写った画像は `images/` に置かない。モザイク前の画像は `_private/`（gitignore 済み）に置く。
- 公開済みの記事や本の slug は変えない。
- 記事や本を追加したり状態が変わったりしたら、README.md の「コンテンツ一覧」を更新する。
- commit と push は、ユーザーに頼まれたときだけ行う（push すると公開される）。

## 文章

- 記事、本のチャプター、構成案などの日本語を書く・見直す・直すときは、.claude/skills/zenn-writing/SKILL.md に従う。Codex 向けに .agents/skills/zenn-writing にリンクを置いてある。
- 機械チェックは textlint を使う（設定は .textlintrc.json、プリセットは ja-technical-writing と ai-writing）。原稿は `npm run lint`、planning/ の文書は `npm run lint:planning` で確認する。

## フィードバック

運用の詳細は docs/feedback.md に書いてある。

- 新しい企画を作るときは、planning/_templates/feedback.md をコピーして feedback.md を置く。
- 構成案や原稿を見てほしいときは、Plannotator（mcp__plannotator__plannotator の annotate）で対象ファイルを開き、返ってきた指摘を待つ。
- 指摘に対応したら、feedback.md の「対応済み」に、日付と何をしたかを書く。対応しなかった指摘も、理由を書いて残す。
- 原稿にある `<!-- FB: -->` マーカーは、対応したら消す。公開する前に `npm run fb` を実行し、何も出てこないことを確認する。
- Orca で作業していてレビュー待ちになったら、次のコマンドでワークスペースの状態を in-review にする。

  ```sh
  orca worktree set --worktree active --workspace-status in-review --unread --comment "<見てほしいこと>"
  ```
- ユーザーにファイルを示すときは絶対パスで書く。
