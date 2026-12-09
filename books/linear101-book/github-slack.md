---
title: "GitHub と Slack を連携する"
---

The Linear Method は「仕事のための仕事（busy work）」を減らすことを重視しています。**GitHub** と **Slack** をつないでおくと、コードを書く流れやチャット上の相談がそのまま Linear に反映され、ステータス更新や転記の手間が大きく減ります。どちらも Free プランから使え、Admin が `Settings > Integrations` から設定します。

## GitHub 連携: PR の動きに合わせてステータスを自動で進める

| PR の動き | 既定のステータス変化 |
|---|---|
| **PR を開く** | `In Progress` に移る |
| **PR をマージする** | `Done` に移る |

GitHub 連携を使う一番のメリットは、エンジニアが手動でボードを動かさずに済むことです。PR のブランチ名やタイトルに `ENG-123` のような Issue ID を入れるだけで PR と Issue がひも付き、PR の状態に合わせてステータスが自動で進みます。この自動更新ルールは Team ごとに変えられ、マージ先ブランチごとに別のステータスを指定できます。PR の説明に `Fixes ENG-123` のような Magic words を書いておけば、マージ時に完了させるか、ひも付けだけにとどめるかも選べます。

![PR 自動更新](/images/linear101-book/github-pr-automation.png)
*Pull request automations。PR の作成やマージに合わせて移るステータスを指定（出典: Linear 公式ドキュメント）*

設定はワークスペース全体の接続と、メンバーごとの個人アカウント接続の 2 段階です（個人接続をしないと GitHub 上の操作が本人の名前で記録されません）。1 つの GitHub Organization に接続できる Linear ワークスペースは 1 つだけです。設定後に作られた GitHub Issues との一方向・双方向同期にも対応しています（既存の Issue の移行は第 13 章）。

![GitHub Issues 同期の設定画面](/images/linear101-book/github-issue-sync.png)
*GitHub Issues 同期の設定画面。リポジトリごとに同期先の Team を紐付ける（出典: Linear 公式ドキュメント）*

## Slack 連携: チャットの相談を流さずに Issue 化する

| 機能 | できること |
|---|---|
| **メッセージから Issue 作成** | メッセージのメニュー、`/linear`、`@Linear` から Issue を起こす |
| **スレッド同期** | Slack のスレッドと Issue のコメントを連動させ、完了・取り消し時もスレッドへ通知する |
| **リンク展開** | Slack に貼った Linear の URL から Issue の概要を表示する |
| **通知連携** | 個人通知を DM で受け取り、Team・Project・View の更新をチャンネルへ流す |
| **@Linear（Linear Agent）** | Slack から Issue 作成や情報検索を依頼する（第 14 章） |

チャットで出たバグ報告や相談は、そのままにしておくと流れて消えがちです。Slack と連携しておくと、`@Linear` やメッセージのメニューからその場で Issue を起こし、Slack のスレッドと Issue のコメントを双方向に同期できます。なお、メッセージのメニューから Issue を作れるのは Linear のアカウントを持つユーザーに限られます。アカウントを持たない社内メンバーからの依頼は、Business 以上の **Linear Asks** で受け付けます（第 14 章）。

![Slack スレッド同期](/images/linear101-book/slack-synced-thread.png)
*Slack スレッドと同期した Issue の Activity 欄。@Linear 作成から返信まで連動（出典: Linear 公式ドキュメント）*

## 公式ドキュメント

- [GitHub](https://linear.app/docs/github)
- [Slack](https://linear.app/docs/slack)
- [Pricing](https://linear.app/pricing)
