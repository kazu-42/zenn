---
title: "Workspace と Team"
---

Linear の組織は、会社全体の器である **Workspace** と、その中で作業を回す **Team** の 2 階層でできています。Jira の Project に相当するのが Linear の Team であり、ここを押さえると画面の構造が一気に分かりやすくなります。

## 1 つの Workspace に全社をまとめる

**Workspace** は、1 つの組織の Issue、Team、Project をすべて収める器です。Linear は 1 組織につき 1 Workspace を勧めています。1 つにまとめておけば、別の Team の Issue を作ったり、複数 Team で 1 つの Project を共有したりでき、組織が分断されません。

Workspace ごとに `linear.app/example` の形の URL が割り当てられ、1 つのアカウントで複数の Workspace を切り替えられます。

## Team を単位にして開発リズムを分ける

**Team** は、一緒に働くことが多いメンバーをまとめる単位です。Issue は必ず 1 つの Team に属し、次のような「日々の開発のルール」を Team ごとに独立して持てます。

| Team ごとに決めるもの | 役割 |
|---|---|
| **Workflow**（第 6 章） | ステータスの名前や並び順 |
| **Cycle**（第 8 章） | 作業期間の長さや Cooldown の有無 |
| **Team 専用の Label**（第 7 章） | その Team だけで使う分類 |
| **Estimate の尺度**（第 7 章） | 見積もりを使うかどうかと単位 |

各 Team には短い識別子を付け、Issue には `ENG-123` のような ID が振られます。

![Team の概要画面](/images/linear101-book/team-home.png)
*Team の概要画面。メンバー、Team settings、Sub-teams が 1 ページにまとまっている（出典: Linear 公式ドキュメント）*

分け方に迷ったら、最初は全員を 1 つの Team で始めて問題ありません。開発リズムや Workflow を分けたい領域が出てきたときに Team を増やせます。Business 以上では、親 Team の Cycle や Label を引き継ぐ **Sub-team** も作れます。

## 役割（Role）とアクセス範囲

メンバーには役割（**Role**）を割り当てます。利用できる役割はプランによって変わります。

| 役割 | できること | 使えるプラン |
|---|---|---|
| **Admin** | メンバー管理など Workspace の日常的な管理 | すべて |
| **Member** | 参加できる Team での通常操作（管理画面は不可） | Basic 以上 |
| **Guest** | 追加された Team 内での通常操作（通常メンバーと同料金） | Business 以上 |
| **Team owner** | 自分の Team の設定管理 | Business 以上 |
| **Workspace owner** | 請求・セキュリティ・監査ログを含む全管理 | Enterprise |

Business 以上では Team を **Private** に設定し、メンバー以外から見えない空間も作れます。

## 公式ドキュメント

- [Workspaces](https://linear.app/docs/workspaces)
- [Teams](https://linear.app/docs/teams)
- [Sub-teams](https://linear.app/docs/sub-teams)
- [Members and roles](https://linear.app/docs/members-roles)
- [Concepts](https://linear.app/docs/conceptual-model)
- [Issues](https://linear.app/docs/creating-issues)
- [Jira importer](https://linear.app/docs/jira-to-linear)
- [Pricing](https://linear.app/pricing)
