---
title: "Project、Milestone、Initiative"
---

第 8 章の Cycle が「いつやるか」で Issue を区切るのに対し、**Project**・**Milestone**・**Initiative** は「何を作るか」「どの目標に向かうか」で作業を束ねる単位です。1 つの Issue は Cycle と Project の両方に同時に入れられるため、日々の開発リズムと成果物ごとの進捗を別軸で追えます。

## 3 つの単位の階層と役割

```mermaid
graph TB
    I[Initiative] --> P1[Project A]
    I --> P2[Project B]
    P1 --> M1[Milestone 1]
    P1 --> M2[Milestone 2]
    M1 --> IS1[Issue]
    M2 --> IS2[Issue]
    P2 --> IS3[Issue]
```

| 単位 | 役割 | 特徴 |
|---|---|---|
| **Initiative** | 会社や組織の大きな目標ごとに複数の Project を束ねる | 配下の Project の進捗を横断して追える。**Sub-initiative** で階層化も可能（2026-12 時点で全プラン対応） |
| **Project** | 機能リリースやデザイン刷新など、明確な成果物に向けて Issue をまとめる | Jira の Project ではなく Epic に近い。複数の Team で共有できる |
| **Milestone** | 1 つの Project の中をさらに段階に分ける | 紐付けた Issue から完了率が自動表示される。大きくなれば Project へ変換可能 |

## Project を小さく切り、進捗を 1 か所で共有する

1 つの Issue が入れる Project は 1 つだけですが、1 つの Project には複数の Team の Issue をまとめられます。デザイン・バックエンド・フロントエンドのように複数 Team が関わるリリースでも、1 つの Project に集約すれば全体の進み具合が一目で見えます。

Project には責任者として 1 人の **Lead** を置き、進捗は **Project update**（`On track` / `At risk` / `Off track` と状況の説明）で共有します。ステータスや Issue を 1 件ずつ追いかけなくても、関係者が現在の健康状態をつかめる仕組みです。

![Project 概要](/images/linear101-book/project-overview.png)
*Project の概要画面。Initiative、参加 Team、最新の Project update が 1 か所にまとまる（出典: Linear 公式ドキュメント）*

The Linear Method（第 3 章）では、「1〜3 人のチームが 1〜3 週間で終えられる規模」に Project を切るよう勧めています。終わりの見えない長期 Project は避け、段階を分けたいときは **Milestone** を使います。

## Initiative・ビュー・Label の使い分け

複数の Project をまとめて見たいときは、目的に応じて次の 3 つを使い分けます。

| やりたいこと | 使う機能 |
|---|---|
| 共通の目標に向けて意図して選んだ Project を束ねる | **Initiative** |
| フィルタ条件に合う Project を自動で一覧化する | **Project のビュー** |
| 1 つの Initiative の階層に収まらない横断的な分類をする | **Label** |

## 公式ドキュメント

- [Concepts](https://linear.app/docs/conceptual-model)
- [Projects](https://linear.app/docs/projects)
- [Project milestones](https://linear.app/docs/project-milestones)
- [Initiatives](https://linear.app/docs/initiatives)
- [Initiative and Project updates](https://linear.app/docs/initiative-and-project-updates)
- [Jira to Linear](https://linear.app/docs/jira-to-linear)
- [The Linear Method: Scope projects down](https://linear.app/method/scope-projects)
