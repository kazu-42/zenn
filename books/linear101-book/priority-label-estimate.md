---
title: "Priority、Label、Estimate"
---

Issue には、優先度を示す **Priority**、分類に使う **Label**、見積もりを表す **Estimate** の 3 つを設定できます。どれも細かい設定を増やしすぎない設計になっており、チーム全体で意味を揃えやすいのが特徴です。

## Priority: 5 段階固定で迷いを減らす

**Priority** は次の 5 段階で固定されており、独自の値を増やしたり名前を変えたりはできません。どの Team でも同じ尺度になるため、複数 Team をまたいで見ても優先度の意味がぶれません。

| 値 | 意味 |
|---|---|
| **No priority** | 優先度なし |
| **Low** | 低 |
| **Medium** | 中 |
| **High** | 高 |
| **Urgent** | 緊急（担当者に通知・メール送信） |

![Priority の選択メニュー](/images/linear101-book/priority-menu.png)
*Issue の Priority 選択メニュー。No priority から Urgent までの 5 段階から選ぶ（出典: Linear 公式ドキュメント）*

**Urgent** を付けると担当者に通知が届き、メール通知を有効にしている人には緊急メールも送られます。本当にすぐ対応してほしいものだけに絞って使うと効きます。

## Label: 共通分類とチーム固有分類を分ける

**Label** には、Workspace 全体で共有するものと、1 つの Team だけで使うものの 2 種類があります。`Bug` のように全 Team で揃えて集計したい分類は Workspace 用、特定の Team にしか関係しない分類は Team 用に分けて作ります。

複数の Label は **Label group** で 1 階層だけまとめられ、グループごとに単一選択（既定）と複数選択を切り替えられます。単一選択のグループを使えば、バグや機能追加のように 1 つに決めたい種別をきれいに管理できます。

![Issue labels](/images/linear101-book/labels-group.png)
*Issue labels の設定画面。Single-select / Multi-select 切り替えや Archive が選べる（出典: Linear 公式ドキュメント）*

Label を削除するとすべての Issue から外れて元に戻せません。使わなくなった Label は削除せずアーカイブしておくと、過去の履歴を保ったまま新規利用だけを止められます。

## Estimate: 必要な Team だけで見積もりを付ける

**Estimate** は Scrum のストーリーポイントに当たる値です。すべての Team で一律に使うのではなく、必要な Team だけで有効化し、次の 4 つの尺度から選びます。

| 尺度 | 値 |
|---|---|
| **Exponential** | 1、2、4、8、16 |
| **Fibonacci** | 1、2、3、5、8 |
| **Linear** | 1、2、3、4、5 |
| **T-Shirt** | XS、S、M、L、XL |

**T-Shirt** を選んだ場合も、グラフ上では Fibonacci の数値に置き換えて集計されます。

## 公式ドキュメント

- [Issue properties](https://linear.app/docs/issue-property)
- [Parent and sub-issues](https://linear.app/docs/parent-and-sub-issues)
- [Principles & Practices（The Linear Method）](https://linear.app/method/introduction)
