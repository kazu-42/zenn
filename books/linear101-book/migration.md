---
title: "ほかのツールから移行する"
---

Linear には、Jira、GitHub Issues、Asana、Shortcut、Linear から Issue を取り込む公式のインポーターがあります。インポートを実行できるのは Admin だけで、設定の `Import/Export` から移行元を選びます。

![公式インポーターの対応ツール](/images/linear101-book/import-migration.png)
*公式インポーターが対応する主な移行元ツール（出典: Linear 公式ドキュメント）*

| 移行元 | 方法 | 公式ドキュメント |
|---|---|---|
| Jira | 専用のインポーター（API か CSV） | [Jira importer](https://linear.app/docs/jira-to-linear) |
| GitHub Issues | 専用のインポーター | [GitHub Issues importer](https://linear.app/docs/github-to-linear) |
| Asana、Shortcut、Linear | 専用のインポーター | [Import Guide](https://linear.app/docs/import-issues) |
| Backlog などそれ以外 | CSV ファイルを使う CLI importer | [CLI Importer](https://linear.app/docs/cli-importer) |

## 何を持ってくるかを決める

公式の GitHub Issues importer のガイドでは、すべて持ってくるか、何も持ってこずに始め直すか、最近と進行中の Issue だけを移すかの 3 つが挙げられています。顧客事例では、Opendoor は始め直す方針を選び（[Opendoor](https://linear.app/customers/opendoor)）、Automattic は進行中の作業に絞って数千件の GitHub の Issue を移しています（[Automattic](https://linear.app/customers/automattic)）。

## 移行前に押さえておく点

移行元の Project は Linear の Team に、Epic は Project に当たります（第 4 章）。移行にあたっては、次の点に注意します。

- 担当者: Linear に未登録の人は外部ユーザーとして扱われ、作成者として記録されるが担当者にはならない
- 取り込み先の Team: Jira の Issue 番号をそのまま引き継げるのは、新しい Team か Issue が 0 件の Team に取り込むときだけ
- 移らないもの: Jira と GitHub Issues のカスタムフィールド（CSV 移行ではコメントと Project も移らない）

Jira から移行する場合は、Jira Sync で同期しながら、段階的に移す間だけ両方を併用できます。

## 公式ドキュメント

- [Import Guide](https://linear.app/docs/import-issues)
- [Jira importer](https://linear.app/docs/jira-to-linear)
- [Jira](https://linear.app/docs/jira)
- [GitHub Issues importer](https://linear.app/docs/github-to-linear)
- [CLI Importer](https://linear.app/docs/cli-importer)
- [Migration guide](https://linear.app/switch/migration-guide)
