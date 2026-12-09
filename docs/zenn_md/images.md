# 画像

## 置き場所

リポジトリ直下の `images/` に置く。中の階層は自由。記事ごとにディレクトリを分けると管理しやすい。

```
.
├── articles
│   └── my-article-slug.md
└── images
    └── my-article-slug
        └── diagram.png
```

## 参照方法

`/images/` から始まる**絶対パス**で書く。

```md
![](/images/my-article-slug/diagram.png)
```

次の書き方は誤り: `../images/x.png`、`//images/x.png`

## 制約

- 使える形式: `.png` `.jpg` `.jpeg` `.gif` `.webp`
- 1 ファイル **3MB 以内**。超えるとデプロイでエラーになる。
- `npx zenn preview` でプレビューできる（CLI 0.1.93 以降）。
- GitHub から画像を消すと、Zenn からも消える。記事が参照している画像は消さないこと。
- 画像を差し替えた後、最大 1 分ほど古い画像のまま表示されることもある。

## 別の方法

- Zenn の[画像アップローダー](https://zenn.dev/dashboard/uploader)にアップロードし、その URL を貼る
- Gyazo などの外部サービスの URL を貼る
