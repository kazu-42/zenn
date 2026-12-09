---
title: "The Linear Method の考え方"
---

`The Linear Method` は、Linear 社が https://linear.app/method で公開している設計思想のドキュメントです。操作説明書ではなく、8 つの原則と 12 の実践を中心に Linear の土台となる考え方をまとめています。

## 核となる考え方

Linear の機能設計に直結する主な考え方は次の 4 点です。

- 全力で走らず、勢いを保つ（Create momentum – don't sprint）。終わりに向けて急ぐのではなく、2 週間程度の Cycle でリズムを作り、終わらなかった Issue は自動で次に移す
- ユーザーストーリーを書かない（Write issues not user stories）。ユーザーストーリーを anti-pattern（避けるべきやり方）と位置づけ、何の作業かを短いタイトルで直接書き、毎週いくつか終えられる小ささに切るよう勧めている
- Backlog を小さく保つ（Keep a manageable backlog）。すべての要望を取っておかなくてよく、大事なものはまた出てくるという立場を採る
- 作り手と分かりやすさを優先する。仕事のための仕事（busy work）を減らし、目的に特化した設計を採る。新しい用語を作らず、Project には責任者を明示し、Issue の担当は 1 人にする

不具合の修正や改善も機能開発と同じ Cycle に入れ、Project から Issue を選んで日々の作業を目標につなぐことも勧められています。

## Scrum の用語との対応

Linear には Scrum の 5 つのイベントや Sprint Goal の専用機能がありません（第 8 章）。無理に Scrum の運用へ寄せるのではなく、まずは The Linear Method のやり方に沿って使い始めることを勧めます。

Scrum に慣れている人向けに、近い概念どうしの対応を並べると次のようになります。

- Sprint は `Cycle` に当たる（第 8 章）
- Product Backlog は `Backlog` カテゴリのステータスに当たる（第 6 章）
- Story Point は `Estimate`（第 7 章）、Velocity は Cycle の `Capacity`（第 8 章）に当たる

## 読むときの前提

The Linear Method は Linear 社の意見であり、従わなくても Linear は使えます。Project を 1〜3 人・1〜3 週間とする目安（`Scope projects down`）には「初期の段階では」という前置きがあります。`Set useful goals` も創業者に向けて書かれています。

## 公式ドキュメント

- [The Linear Method](https://linear.app/method)
- [Principles & Practices](https://linear.app/method/introduction)
- [Scope projects down](https://linear.app/method/scope-projects)
- [Write issues not user stories](https://linear.app/method/write-issues-not-user-stories)
- [Set useful goals](https://linear.app/method/set-useful-goals)
- [Cycles](https://linear.app/docs/use-cycles)
- （参考）[Scrum Guide](https://scrumguides.org/scrum-guide.html)
