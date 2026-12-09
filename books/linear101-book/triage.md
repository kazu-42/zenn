---
title: "Triage: チーム外からの依頼を受け付ける"
---

`Triage` は、Team の外から来た Issue をいったん受ける受信箱です。内容を確認し、項目や優先度を整えてから Workflow に進めます。Scrum にはない仕組みで、Team メンバーが作った Issue と外からの依頼の入口を分けられます（Free を含むすべてのプランで Team ごとに有効化可能）。

## Triage に入る Issue

Triage を有効にした Team では、次の Issue が Backlog に直接積まれず、まず `Triage` に入ります。

- Slack や Sentry などの連携から作られた Issue
- Triage の画面を開いた状態で作った Issue
- その Team に所属していない Workspace メンバーが作った Issue

![Triage の受信箱画面](/images/linear101-book/triage-inbox.png)
*Team の Triage 一覧。Intercom や Sentry、他メンバーからの計画外タスクが 1 か所に集まる（出典: Linear 公式ドキュメント）*

## 届いた Issue のさばき方

| 操作 | 意味 | 結果 |
|---|---|---|
| **Accept** | 受け入れる | Team の Workflow に入る |
| **Decline** | 断る | Canceled カテゴリのステータスになる |
| **Mark as duplicate** | 重複として処理する | 既存の Issue にまとめられ、Canceled カテゴリのステータスになる |
| **Snooze** | いったん保留する | 決めた時刻まで、または新しい動きがあるまで一覧から隠れる |

Triage の Issue を開くと、右上にこの 4 つの操作ボタンが並びます。`Decline` では断った理由をコメントで残せ、`Mark as duplicate` では添付ファイルや顧客からの要望がまとめ先の Issue に移ります。判断材料が足りないときは、作成者に確認しつつ `Snooze` で保留します（Snooze した Issue は既定でほかのメンバーの一覧からも隠れます）。Business 以上のプランでは、左側に `Triage Intelligence` による Label や類似 Issue の提案も表示されます。

![Triage の詳細画面](/images/linear101-book/triage-actions.png)
*Triage の詳細画面。右上に 4 操作ボタン、左に Business 以上の Triage Intelligence の提案が出る*
<!-- TODO: 要確認 重複として処理した Issue のステータス名（Triage のページは Canceled の status type、Issue properties のページは Duplicate ステータスと書いている） -->

## Backlog を小さく保つ

The Linear Method では、届いた依頼をすべて Backlog に残さないよう勧めています。重要な依頼はまた届き、優先度の低い依頼はどうせ手を付けられないためです。Triage で `Decline` した Issue は Backlog に積まれず、受け入れた Issue だけが残ります。

Business 以上のプランでは、当番割り当て（`Triage responsibility`）や条件振り分け（`Triage rules`）を自動化できます。AI が重複や似た Issue・担当者・Label を提案する `Triage Intelligence` や、外部から依頼を受ける `Linear Asks` も同じプランの機能です（第 14 章）。

## 公式ドキュメント

- [Triage](https://linear.app/docs/triage)
- [Triage Intelligence](https://linear.app/docs/triage-intelligence)
- [Linear Asks](https://linear.app/docs/linear-asks)
- [Issue properties](https://linear.app/docs/issue-property)
- [Teams](https://linear.app/docs/teams)
- [Principles & Practices（The Linear Method）](https://linear.app/method/introduction)
- [Pricing](https://linear.app/pricing)
