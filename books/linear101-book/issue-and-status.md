---
title: "Issue とステータス"
---

**Issue** は Linear における作業の基本単位で、進み具合は **Status** で表します。バグ修正や機能開発、社内からの依頼まで、作業の種類を問わずすべて Issue として登録し、分類が必要なときだけ Label（第 7 章）を付けます。

## ユーザーストーリーではなく具体的な作業を書く

作成時に必須なのはタイトルとステータスだけです。担当者や Priority などはあとから付けられます。

The Linear Method では、ユーザーストーリー形式（「〜として、〜したい」）をアンチパターンとしています。代わりに、誰かがすぐ手を付けられる具体的な作業を短いタイトルで書き、説明欄には必要な背景とリンクだけを残すやり方を勧めています。Scrum の PBI をそのまま持ち込むと粒度が大きくなりがちなので、作業単位まで落として登録するのが Linear らしい使い方です。

## ステータスは自由、5 つのカテゴリは固定

Team を作ると、既定で 5 つのステータスが用意されます。

| ステータス | 意味 | カテゴリ（固定） |
|---|---|---|
| **Backlog** | いつかやる | Backlog |
| **Todo** | やることが決まった | Unstarted |
| **In Progress** | 作業中 | Started |
| **Done** | 完了 | Completed |
| **Canceled** | 取りやめ | Canceled |

どのステータスも、この 5 つのカテゴリ（`Backlog` → `Unstarted` → `Started` → `Completed` / `Canceled`）のどれかに属します。

各カテゴリ内のステータスは、名前・色・数・並び順を Team ごとに自由に変えられます（各カテゴリに 1 つ以上必要）。一方で 5 つのカテゴリの骨格を固定しているため、Team ごとにステータス名が違っても「着手済みか」「完了か」の判定がぶれません。また、Scrum の Product Backlog が独立した一覧なのに対し、Linear の Backlog はステータスの 1 カテゴリとして扱われます。

![Issue statuses](/images/linear101-book/workflow-statuses.png)
*Team 設定の Issue statuses。Backlog・Unstarted・Started などのカテゴリごとに並ぶ（出典: Linear 公式ドキュメント）*

このほか、Team の外から来た Issue をいったん受ける **Triage**（第 10 章）や、重複として処理した Issue が自動で移る **Duplicate** といった組み込みステータスがあります。

## Sub-issue で 1 つの作業を分ける

1 つの Issue に収まらないものの、Project を立てるほど大きくない作業は **Sub-issue** に分けます（Jira の Sub-task に相当）。元の Issue は親（parent）と呼ばれます。

Sub-issue には Team や Priority、Project などが親から引き継がれますが、作ったあとに別の Team や担当者へ移すこともできます。Team の設定で、Sub-issue の完了に合わせて親 Issue を自動で完了させる連動も可能です。

## 公式ドキュメント

- [Issues](https://linear.app/docs/creating-issues)
- [Issue properties](https://linear.app/docs/issue-property)
- [Parent and sub-issues](https://linear.app/docs/parent-and-sub-issues)
- [Concepts](https://linear.app/docs/conceptual-model)
- [Write issues not user stories（The Linear Method）](https://linear.app/method/write-issues-not-user-stories)
