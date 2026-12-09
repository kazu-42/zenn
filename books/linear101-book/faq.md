---
title: "よくあるつまずきと FAQ"
---

## 連休の週は Cycle をどうするか

Cycle は決めた間隔で自動的に作られるため、連休があっても日程は自動でずれません。期間を変えたいときは、まだ始まっていない Cycle の `…` メニューから開始日と終了日を変更します。終わった Cycle の日付は変更できません。

![Cycle の日付変更](/images/linear101-book/cycle-adjust-dates.png)
*開始前 Cycle の Change cycle dates メニュー。1 week cooldown の表示も確認できる（出典: Linear 公式ドキュメント）*

## 終わらなかった Issue はどうなるか

Cycle が終わると、未完了の Issue は次の Cycle に自動で移り、終わった Cycle に残しておくことはできません。持ち越したくない Issue は、Backlog や取り消しへ移しておきます（第 8 章）。

## チームの途中から Cycle を使い始めたい

公式ドキュメントでは、まず今日から始まる Cycle を作り、次の Cycle の開始日を本来の間隔に合わせる方法が勧められています。

## エンジニア以外の人の作業はどこに置くか

アカウントがある人なら、エンジニアの Team の Triage に依頼を出すか（第 10 章）、専用の Team を作ります（Team 数は Free で 2 つ、Basic で 5 つまで）。アカウントがない人からの依頼は、Slack やメールで受け付けられる Linear Asks（Business 以上、第 14 章）を使います。

## 無料プランで 250 件を超えたらどうなるか

Free プランで作れる Issue は 250 件までです。有料プランを解約したときに 250 件を超えていると新しい Issue を作れなくなりますが、既存のデータは消えません。

<!-- TODO: 要確認 Free プランで 250 件に達したときの画面の表示と、アーカイブ済みや削除済みの Issue が 250 件に数えられるか -->

## 間違えて Issue を消してしまった

消した直後なら `Cmd/Ctrl` + `Z` で元に戻せます。時間がたった場合も、Team のアーカイブ（`Recently deleted issues`）に 30 日間残るため、その間は復元できます。

## Issue を自分でアーカイブしたい

Linear では Issue を手動でアーカイブできません。完了か取り消しになった Issue は、設定した期間がたつと自動でアーカイブされます。期間の変更や、一定期間更新されていない Issue の自動クローズ（Auto-close）は Team の設定で変えられます。

## GitHub をつないだのに PR が Issue につながらない

すでに開いている PR をひも付けるには、PR のタイトルか説明に Issue の ID を書き足します（コメントに書いてもひも付きません）。また、1 つの GitHub Organization や個人アカウントに接続できる Linear のワークスペースは 1 つだけです。連携自体が動かないときは、GitHub 側で連携を外し、`https://linear.app/reset` でリセットしたあとつなぎ直す手順が公式 FAQ に載っています（第 12 章）。

## 公式ドキュメント

- [Cycles](https://linear.app/docs/use-cycles)
- [Triage](https://linear.app/docs/triage)
- [Linear Asks](https://linear.app/docs/linear-asks)
- [Pricing](https://linear.app/pricing)
- [Billing and plans](https://linear.app/docs/billing-and-plans)
- [Delete and archive issues](https://linear.app/docs/delete-archive-issues)
- [GitHub](https://linear.app/docs/github)
