---
title: "用語マップ: Linear と Scrum、Jira、Backlog の対応表"
---

## 対応表

Linear の用語と、Scrum Guide、Jira、Backlog で近い役割のものを対応付けました。「—」は、近い用語や機能がないことを表します。

| Linear | Scrum | Jira | Backlog |
|---|---|---|---|
| `Workspace` | — | サイト | スペース |
| `Team` | Scrum チーム | Project（スペース） | プロジェクト |
| `Issue` | プロダクトバックログアイテム | Story、Task、Bug | 課題 |
| `Sub-issue` | — | Subtask | 子課題 |
| `Project` | — | Epic | — |
| `Milestone` | — | Version | マイルストーン |
| `Initiative`（大きな目標） | プロダクトゴール | Initiative | — |
| `Cycle`（繰り返す作業期間） | スプリント | Sprint | — |
| `Cooldown`（休み期間） | — | — | — |
| `Triage`（受付） | — | — | — |
| `Status` | — | Status | 状態 |
| `Priority`（優先度） | — | Priority | 優先度 |
| `Label` | — | Label、Component、Issue type | 種別、カテゴリー |
| `Estimate`（見積もり） | — | Story Point | — |
| `Views` | — | フィルター、ボード | — |
| `Timeline` | — | ロードマップ | ガントチャート |

左のサイドバー上部には Workspace 全体の `Initiatives`・`Projects`・`Views`・`Teams` が並びます。その下の各 Team の中に `Triage`・`Issues`・`Cycles`・`Projects`・`Views` が入ります。

![サイドバーと Teams](/images/linear101-book/teams-page.png)
*サイドバーの階層と Teams 一覧。Team の下に Triage・Issues・Cycles などが並ぶ（出典: Linear 公式ドキュメント）*

## 名前が同じで中身が違う語

Linear の `Project` は 1 つの成果物に向けて Issue をまとめる単位で、Jira の Epic に近い役割です。Jira の Project や Backlog のプロジェクトのように作業全体を入れる器ではなく、その役割を担うのは `Team` です。

Scrum の Product Backlog は、プロダクトに必要なものを並べた一覧です。一方、Linear の `Backlog` は、`Unstarted`（未着手）より前に置かれるステータスのカテゴリーの 1 つです。

## Linear にしかない語

`Triage` は、チームの外から来た Issue を受け付ける箱です。Slack などの連携や Team 外のメンバーが作った Issue がここに入ります（第 10 章）。

`Cooldown` は、Cycle と Cycle のあいだに置ける休み期間で、技術的負債の返済や計画に充てる時間です。Issue は割り当てられず、置くかどうかは Team ごとに選べます。

## Scrum にあって Linear にない語

Linear の Cycle には、Sprint Goal を扱う機能がありません。Sprint Planning、Daily Scrum、Sprint Review、Sprint Retrospective のようなイベント向けの機能もありません。

また、Scrum の Sprint が 1 か月以内なのに対し、Linear の Cycle は 1〜8 週間から選べます。未完了の Issue は原則として次の Cycle に自動で移り、Jira のように Sprint 完了時に移動先を選ぶ仕組みではありません。

## 公式ドキュメント

- [Concepts](https://linear.app/docs/conceptual-model)
- [Teams](https://linear.app/docs/teams)
- [Projects](https://linear.app/docs/projects)
- [Cycles](https://linear.app/docs/use-cycles)
- [Triage](https://linear.app/docs/triage)
- [Issue properties](https://linear.app/docs/issue-property)
- [Parent and sub-issues](https://linear.app/docs/parent-and-sub-issues)
- [Jira importer](https://linear.app/docs/jira-to-linear)
- [Scope projects（The Linear Method）](https://linear.app/method/scope-projects)
- [Scrum Guide](https://scrumguides.org/scrum-guide.html)
- [What is a Jira space?（Atlassian）](https://support.atlassian.com/jira-software-cloud/docs/what-is-a-jira-software-project/)
- [Complete a sprint（Atlassian）](https://support.atlassian.com/jira-software-cloud/docs/complete-a-sprint/)
- [最初に覚えたい４つの用語（Backlog ヘルプセンター）](https://support-ja.backlog.com/hc/ja/articles/360033760873)
- [発生バージョン/マイルストーン（Backlog）](https://backlog.com/ja/enterprise-help/userguide/userguide106/)
