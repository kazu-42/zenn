---
title: "Cycle と Sprint は何が違うのか"
---

`Cycle` は、決めた期間ごとに Issue をまとめて進める仕組みで、アジャイルの Sprint に近い役割です。

Team ごとに使うかどうかと長さ（1〜8 週間）を決め、有効にすると Linear が先の Cycle を自動で作ります。Sprint のように、毎回手動で次の期間を作って開始する操作は要りません。Scrum Guide は Sprint を 1 か月以下と定めていますが、Cycle は最長 8 週間まで選べます。The Linear Method では 2 週間がもっとも一般的としています。

## Sprint との違い

Scrum の Sprint と比べると、主な違いは次の 4 点です。

| | Scrum の Sprint | Linear の Cycle |
|---|---|---|
| 終わらなかった作業 | 完成の定義を満たさない項目は Product Backlog に戻る | 未完了の Issue は次の Cycle に自動で移る |
| リリースとの関係 | Sprint ごとに使える Increment を作る | Sprint と違ってリリースとは結び付かない |
| 期間と期間のあいだ | 前の Sprint が終わるとすぐ次の Sprint が始まる | `Cooldown`（休み期間）を置ける |
| Sprint Goal とイベント | Sprint Goal と 5 つのイベントがある | 専用の機能はない |

### 未完了の Issue は自動で繰り越される

Cycle が終わると、未完了の Issue は次の Cycle に自動で移ります（`Issues rollover`）。終わった Cycle に未完了の Issue を残しておくことはできません。Scrum のように Product Backlog へ戻して再検討はせず、もうやらない Issue だけ Cooldown の間に Cancel するか Backlog に戻します。

### Cooldown を置ける

`Cooldown` は、Cycle と次の Cycle のあいだに任意で置ける休み期間です。技術的負債の返済や計画に使う時間として用意されており、Issue は割り当てられません。置かなければ、Sprint と同じように間を空けずに回せます。

![Cycle の設定画面](/images/linear101-book/cycle-settings.png)
*Team の Cycle 設定画面。期間の長さ、Cooldown の有無、開始曜日、事前作成する Cycle 数を設定する（出典: Linear 公式ドキュメント）*

### Sprint Goal とイベントの機能はない

Cycle には Sprint Goal の専用欄がなく、Sprint Planning や Daily Scrum といったイベントを進める機能もありません。Linear は Scrum のイベントを回す前提ではなく、Cycle で一定のリズムを保つ設計です（第 3 章）。

## 進み具合の見方

開始前の Cycle には、直近 3 回の実績から見積もる `Capacity`（Velocity に相当）が表示されます。開始後はサイドバーに進み具合のグラフが出ます。

![Cycles の進み具合](/images/linear101-book/cycle-progress.png)
*All cycles の画面。Upcoming・Current・Completed の Cycle と進捗グラフが一覧できる（出典: Linear 公式ドキュメント）*

## 公式ドキュメント

- [Cycles](https://linear.app/docs/use-cycles)
- [Concepts](https://linear.app/docs/conceptual-model)
- [The Linear Method: Principles & Practices](https://linear.app/method/introduction)
- （参考）[Scrum Guide](https://scrumguides.org/scrum-guide.html)
