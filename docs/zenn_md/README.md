# Zenn 執筆ガイド

このリポジトリで Zenn の記事や本を書くときの手順と記法をまとめたメモ。
内容は Zenn 公式ガイドを 2026-12-08 に確認したもの。仕様は変わることがあるので、迷ったら公式を見る。

## 目次

| ファイル | 内容 |
|---|---|
| [setup.md](setup.md) | 環境構築と GitHub 連携 |
| [article.md](article.md) | 記事の作成、Front Matter、slug |
| [markdown.md](markdown.md) | Zenn 独自の Markdown 記法 |
| [images.md](images.md) | 画像の置き場所と参照方法 |
| [publish.md](publish.md) | 公開、更新、削除、予約公開 |
| [book.md](book.md) | 本（books）の作り方 |

## よく使うコマンド

```bash
npx zenn new:article --slug <slug> --title "タイトル" --type tech --emoji 🚀
npx zenn preview          # http://localhost:8000
npm install zenn-cli@latest   # CLI を更新する
```

## 公式ドキュメント

- CLI: https://zenn.dev/zenn/articles/zenn-cli-guide
- CLI のインストール: https://zenn.dev/zenn/articles/install-zenn-cli
- Markdown 記法: https://zenn.dev/zenn/articles/markdown-guide
- GitHub 連携: https://zenn.dev/zenn/articles/connect-to-github
- 画像: https://zenn.dev/zenn/articles/deploy-github-images
- slug: https://zenn.dev/zenn/articles/what-is-slug

> このディレクトリは Zenn にデプロイされない。同期されるのは `articles/`、`books/`、`images/` だけ。
