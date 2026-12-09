# 記事の作成

## 作成

```bash
npx zenn new:article                      # slug はランダム
npx zenn new:article --slug my-article-slug --title "タイトル" --type tech --emoji 🚀
```

`articles/<slug>.md` が作られる。

## Front Matter

```yaml
---
title: "記事のタイトル"
emoji: "🚀"               # アイキャッチの絵文字。1 文字だけ
type: "tech"              # tech: 技術記事 / idea: アイデア記事
topics: ["rust", "aws"]   # タグ
published: false          # true で公開、false で下書き
published_at: 2026-12-10 09:00   # 任意。公開日時
---
```

- `topics` の上限数は公式ページで確認できなかった。一般には 5 個までとされている（未確認）。
- `published_at`
  - 書式は `YYYY-MM-DD` または `YYYY-MM-DD hh:mm`。タイムゾーンは JST。日付だけなら 00:00 になる。
  - 未来の日時を指定して `published: true` で push すると予約公開になる。
  - 過去の日時も指定できる（他サービスからの移行用）。
  - **一度しか設定できない。** 設定した後は変更できない。

## slug のルール

- slug は記事の ID で、URL の一部になる: `https://zenn.dev/<user>/articles/<slug>`
- 使える文字は `a-z`、`0-9`、`-`、`_` で、**12〜50 字**。大文字を含むとエラーになる。
- Zenn 全体で一意にする。他のユーザーが使っている slug も使えない。
- **作成した後は変更できない。** ファイル名を変えると、別の記事として作られる。

## プレビュー

```bash
npx zenn preview              # http://localhost:8000
npx zenn preview --port 3000
npx zenn preview --no-watch   # ファイル監視と自動リロードを止める
```
