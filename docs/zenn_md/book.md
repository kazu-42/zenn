# 本（books）

## 作成

```bash
npx zenn new:book --slug my-book-slug-01
```

```
books/
└── <本の slug>/
    ├── config.yaml          # 本の設定
    ├── cover.png            # 表紙（PNG か JPEG。推奨 500x700px）
    └── <チャプターの slug>.md
```

## config.yaml

```yaml
title: "本のタイトル"
summary: "本の紹介文"            # 有料の本でも公開される
topics: ["markdown", "zenn"]    # 5 個まで
published: true                 # false で下書き
price: 0                        # 0（無料）または 200〜5000（100 円単位）
toc_depth: 2                    # 目次の深さ。0〜3。0 で非表示
chapters:                       # 並び順。ここに書いていないチャプターは同期されない
  - intro
  - chapter-one
```

## チャプター

```md
---
title: "チャプターのタイトル"
free: true   # 有料の本で、このチャプターだけ無料公開する場合
---

本文
```

- チャプターの slug は `a-z0-9-_` で 1〜50 字。同じ本の中では重複できない。
- `chapters` を使わずに、ファイル名で並び順を決めることもできる: `1.intro.md`、`2.chapter-one.md`。このときは `chapters` を空にする。
- チャプターは 1 冊につき最大 100 個。入れ子にはできない。
