# kazu-42 / zenn

[Zenn](https://zenn.dev) に載せる記事と本を、すべてこのリポジトリで管理する。
`main` ブランチへ push すると、Zenn にデプロイされる。

## ディレクトリ構成

```
.
├── articles/            # 記事（Zenn に同期される）  articles/<slug>.md
├── books/               # 本（Zenn に同期される）    books/<slug>/{config.yaml,cover.png,*.md}
├── images/              # 画像（Zenn に同期される）  images/<slug>/*.png
├── planning/            # 企画・調査・構成案（Zenn には同期されない）
│   ├── articles/<slug>/
│   └── books/<slug>/    # 例: planning/books/linear/
├── docs/zenn_md/        # Zenn の書き方メモ
└── _private/            # モザイク前のスクショなど。git の管理対象外
```

Zenn に同期されるのは `articles/`、`books/`、`images/` の 3 つだけ。それ以外のディレクトリは公開されない。

## コンテンツ一覧

| 種別 | slug | タイトル | 状態 | 企画 |
|---|---|---|---|---|
| book | `linear101-book` | Linear 入門 | 下書き公開 | [planning/books/linear](planning/books/linear/outline.md) |

状態は「企画中 → 執筆中 → 下書き公開 → 公開」で書く。

## 作業の流れ

1. `planning/<種別>/<名前>/` に調査メモと構成案を置く
2. 雛形を作る
   - 記事: `npm run new:article -- --slug <slug>`
   - 本: `npm run new:book -- --slug <slug>`
3. `published: false` のまま書き、`npm run preview` で確認する（`http://localhost:8000` で開く）
4. 文章を `npm run lint`（textlint）で確認する。書き方の決まりは .claude/skills/zenn-writing/SKILL.md にある
5. 公開するときは `published: true` にして `main` に push する

フィードバックの方法は [docs/feedback.md](docs/feedback.md) を参照。

細かい記法や仕様は [docs/zenn_md/README.md](docs/zenn_md/README.md) を参照。

## ルール

- slug は `a-z0-9-_`、12〜50 字。**公開後は変えない**（変えると別の記事になる）
- 画像は `images/<記事または本の slug>/` に置き、`/images/...` の絶対パスで参照する（1 枚 3MB まで）
- 社内ワークスペースなどのスクリーンショットは、モザイクをかける前の元画像を `_private/` に置く。公開してよい状態になった画像だけを `images/` に置く
- 記事を削除するときは、Zenn のダッシュボードとリポジトリの両方から消す
