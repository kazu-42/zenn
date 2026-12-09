# セットアップ

## ローカル環境（済み）

Node.js 14 以上が必要。

```bash
npm init --yes
npm install zenn-cli
npx zenn init   # articles/ books/ README.md .gitignore が作られる
```

CLI の表示が zenn.dev と違うときは `npm install zenn-cli@latest` で更新する。

## GitHub 連携（ブラウザで行う）

1. https://zenn.dev/dashboard/deploys の「リポジトリを連携」を開く
2. 「Only select repositories」で `kazu-42/zenn` だけを選び、「Install & Authorize」を押す
3. リポジトリ設定タブ（https://zenn.dev/dashboard/deploys?tab=repo_settings）で、デプロイ対象のブランチを確認する（通常は `main`）

## 注意

- 連携できるリポジトリは最大 2 つ。Private リポジトリでも連携できる。
- リポジトリを変えるときは、連携を解除してから連携し直す。解除しても同期済みの記事は残る。
- デプロイされないとき:
  1. [デプロイ履歴](https://zenn.dev/dashboard/deploys)でエラーを確認する
  2. 履歴が空なら、https://github.com/settings/installations で Zenn Connect の Configure を開き、許可されたリポジトリが Zenn 側の設定と一致しているか確認する
