---
title: "日々の開発で見る画面: Views、My issues、Inbox"
---

Linear で日々の作業を追うときは、すべての Issue を並べるのではなく、役割の異なる 3 つの画面を使い分けます。

| 画面 | 主な用途 | 見る範囲 |
|---|---|---|
| **My issues** | 今日自分が進める作業を確認する | 自分が担当・作成・購読している Issue |
| **Inbox** | 自分あての通知やメンションをさばく | 関係する Issue の更新やコメント |
| **Views** | チームや役割ごとの切り口で状況を追う | 条件で絞り込んで保存した Issue や Project |

## My issues: 自分の作業に集中する

`My issues` は、自分が関わっている Issue を「担当」「作成」「購読中」「最近の活動」の 4 タブでまとめて見られる画面です。担当タブでは、Urgent や進行中の Cycle の Issue など、先に手を付けるべきものが上に並びます。朝いちばんに自分の作業を確認する起点になります。

## Inbox: 通知を 1 か所でさばく

`Inbox` は、自分あての通知が集まる受信箱です。Issue の作成、担当の割り当て、メンションをきっかけに自動で購読され、コメントや状態の変化が届きます。

`Priority` タブを使うと、自分が対応すべき通知を単なる共有や更新と分けて確認できます。読んだ通知を消したり、あとで見返すものを一時的に隠したり（`Snooze`）しながら、未対応の連絡だけを残す使い方に向きます。

![Inbox の一覧画面](/images/linear101-book/inbox-priority.png)
*Inbox の画面。Priority と Other のタブに分かれ、担当割り当てやメンションの通知が集まる（出典: Linear 公式ドキュメント）*

## Views: よく見る切り口をチームで共有する

`Views` は、担当者、ステータス、Label、Project などの条件で絞り込んだ一覧を保存しておける機能です。リストとボードの表示切り替えや、グループ分け・並び順の設定も組み合わせて残せます。

保存した View は、ワークスペース全体で使う `Workspace views` と、チームや Project 単位の `Team views` に分かれます。たとえば「優先度 High 以上のバグ一覧」や「次のリリース向けの未完了 Issue」のような切り口を作っておくと、毎回フィルタを組み直す手間が省けます。

![Custom View の作成画面](/images/linear101-book/custom-views.png)
*Custom View の作成画面。絞り込み条件と保存先の Team を指定して一覧を共有できる（出典: Linear 公式ドキュメント）*

絞り込んだ条件は URL にそのまま反映されるため、一時的な一覧なら View を作らなくても URL を送るだけで共有できます。また、View に `Subscribe`（購読）を設定しておくと、条件に合う Issue が増えたり完了したりしたときに通知や Slack への送信で気付けます。

## 公式ドキュメント

- [My issues](https://linear.app/docs/my-issues)
- [Inbox](https://linear.app/docs/inbox)
- [Custom Views](https://linear.app/docs/custom-views)
- [Filters](https://linear.app/docs/filters)
- [Display options](https://linear.app/docs/display-options)
- [Notifications](https://linear.app/docs/notifications)
