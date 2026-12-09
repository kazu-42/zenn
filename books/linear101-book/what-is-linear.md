---
title: "Linear とは"
---

## Linear の概要

<!-- textlint-disable ja-technical-writing/sentence-length -->
Linear は issue 管理ツールとして有名ですが、公式サイトには「The product development system for teams and agents」（チームとエージェントのためのプロダクト開発システム）と書かれています。
<!-- textlint-enable ja-technical-writing/sentence-length -->

![Linear の基本画面](/images/linear101-book/linear-overview.png)
*Linear の基本画面。左のサイドバーに Workspace や Team、中央に Issue の一覧が並ぶ（出典: Linear 公式ドキュメント）*

公式サイトには、ほかのツールから移った会社の顧客事例があります。

- OpenAI: [Why OpenAI chose Linear and scaled to 3,000 users](https://linear.app/customers/openai)
  - 移る前は、チームごとに別々のツールを使い、チームをまたいで渡した作業が途中で失われることがあった。
  - 2023 年 11 月に小さな試用から始め、約 100 席から 2,000 人以上に広がった。
  - エンジニアが話し合いのあとに自分でチケットを更新するようになり、チーム間の依存関係が見えるようになった。
- Oscar: [How teams at Oscar left one of the world's most complex Jira instances](https://linear.app/customers/oscar)
  - Jira には数百のカスタムフィールドがあり、同じフィールドが部署ごとに別の意味で使われていた。
  - 2025 年 6 月に 600 人以上が 1 か月強で移り、カスタムフィールドとワークフローは持ってこなかった。
  - チャットで来ていた単発の依頼を Linear Asks で管理できるようになった。毎週数時間かけてスプレッドシートから集めていた進捗は、カスタムビューで見られるようになった。
- Automattic: [How Automattic migrated to Linear and unified its product teams](https://linear.app/customers/automattic)
  - 移る前は、製品をまたいだロードマップがなく、会社全体で何を作っているかが見えにくかった。
  - 2025 年に Engineering、Product、Design の約 600 人が移り、GitHub の数千件の issue を、進行中の作業を中心に取り込んだ。
  - 製品群のロードマップが初めて 1 つにまとまり、バグ報告も 1 か所に集まって重複が減った。従業員の 80% 以上が毎週 Linear を使っている。

## Linear の主な概念

Linear では `Issue` を最小の単位として、次の概念で作業を整理します。

| 概念 | 役割 |
|---|---|
| `Issue` | 1 つ 1 つの作業を記録する |
| `Team` | 一緒に作業する人の集まり。Issue は必ずどれか 1 つの Team に入る |
| `Cycle`（繰り返す作業期間） | チームが短い期間の作業を計画する |
| `Project` | 1 つの成果物に向けて、関係する Issue をまとめる |
| `Initiative` | より大きな目標に向けて、関係する Project をまとめる |
| `Views` | 条件で絞り込んだ Issue や Project の一覧を保存し、共有する |

これら全体をまとめる会社単位の入れ物が `Workspace` です。

## ほかの issue 管理ツールとの違い

Jira や Backlog と比べると、Linear には次の 4 つの違いがあります。

1 つ目は、作業を管理する単位が Team であることです。Jira の Project に当たるのは Linear の Team で、Linear の `Project` は Jira の Epic に近い役割です（第 4 章）。

2 つ目は、`Cycle` が Sprint に似ていながらリリースとは結び付いていないことです。1〜8 週間の間隔で自動的に繰り返され、未完了の Issue は原則として次の Cycle に自動で移ります（第 8 章）。

3 つ目は、設定で変えられない部分があることです。`Priority`（優先度）の 5 段階には独自の値を足せず、ステータスもカテゴリーの並び自体は固定です。

4 つ目は、Linear 社が設計の原則と実践を The Linear Method として公開していることです。Issue はユーザーストーリーではなく、結果がはっきりしたタスクとして書くよう勧めています（第 3 章）。

## 料金プラン

料金プランは次の 4 つで、金額は年払い時の 1 人あたりの月額です。

| | Free | Basic | Business | Enterprise |
|---|---|---|---|---|
| 料金 | $0 | $10 | $16 | 個別見積もり（年払いのみ） |
| メンバー数 | 無制限 | 無制限 | 無制限 | 無制限 |
| Team 数 | 2 | 5 | 無制限 | 無制限 |
| Issue 数 | 250 | 無制限 | 無制限 | 無制限 |

Business 以上では分析の `Insights` や `Linear Asks`、プライベートチームなどが使え、Enterprise では SAML・SCIM や監査ログが加わります（第 14 章）。

`Cloud coding agent` や `Automations` を動かすには、どのプランでも前払いの AI クレジットが要ります。

## 公式ドキュメント

- [Linear（トップページ）](https://linear.app)
- [Customers](https://linear.app/customers)
- [Concepts](https://linear.app/docs/conceptual-model)
- [Workspaces](https://linear.app/docs/workspaces)
- [Creating issues](https://linear.app/docs/creating-issues)
- [Issue properties](https://linear.app/docs/issue-property)
- [Cycles](https://linear.app/docs/use-cycles)
- [Principles & Practices（The Linear Method）](https://linear.app/method/introduction)
- [Write issues not user stories](https://linear.app/method/write-issues-not-user-stories)
- [Pricing](https://linear.app/pricing)
- [AI credits](https://linear.app/docs/ai-credits)
