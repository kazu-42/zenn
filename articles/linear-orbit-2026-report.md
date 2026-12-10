---
title: "Linear 年次カンファレンス「Orbit 2026」まとめ — 新発表「The new Linear」6 つの柱"
emoji: "🛰️"
type: "tech"
topics: ["linear", "ai", "aiagent", "開発生産性", "カンファレンス"]
published: true
---

2026 年 3 月の「[Issue tracking is dead](https://linear.app/next)」を起点に、Linear は Issue Tracker から「コンテキストを実行へ変える開発システム」へ構造転換してきました。その転換後初となる年次カンファレンス **[Orbit](https://orbit.linear.app/)** が 12 月 9 日（現地時間）にサンフランシスコで開かれると知り、個人的にも楽しみにしていました。

そして迎えたキーノートで発表されたのが、その集大成となる **[The new Linear](https://linear.app/releases/2026)** です。

@[youtube](cqUgMrqNsog)

## Orbit 2026 の開催概要とテーマ

Orbit 2026 の中心テーマは「**If we can produce more software than ever, what does it take to make it good?**」です。かつてないほど大量のソフトウェアを生み出せる時代において、品質を保つ条件を問う内容でした。

CEO の Karri Saarinen 氏や CTO の Tuomas Artman 氏ら Linear メンバーが登壇しました。外部からも Nothing CEO の Carl Pei 氏、Will Larson 氏、Runway の Kieran Klaassen 氏らが参加しています。プログラムはキーノートや Diffs / Review のデモに加え、「Everything that hasn't changed」などのセッションで構成されました。

発表にあわせて公式サイト（[linear.app](https://linear.app/)）のタグラインも「Where your team plans, builds, and reviews software」へ刷新されています。人間同士の引き渡し（ハンドオフ）を前提とした従来の課題管理から離れ、開発の 4 段階を 1 つのシステムへ統合する構成が示されました。

![The new Linear（Linear system）全体像](/images/linear-orbit-2026-report/the-new-linear-architecture.png)

## 発表された「The new Linear」6 つの柱

公式発表動画および [The new Linear](https://linear.app/releases/2026) で示された 6 つの柱と、2026 年 12 月 10 日時点の提供状況は次のとおりです。

| 機能 | 提供状況 | 概要 | 公式ページ |
|---|---|---|---|
| **Workbench** | Beta | Linear Code・外部クラウド・ローカルの各エージェントを Project 配下で束ねるクラウド IDE | [linear.app/workbench](https://linear.app/workbench) |
| **Linear Code** | 提供中 | Issue の文脈を知るクラウドコーディングエージェント。ブラウザ自動テストや BYOK に対応 | [linear.app/code](https://linear.app/code) |
| **Review Agent** | Beta（UI は提供中） | コードだけでなく製品意図・過去の決定・他チームとの重複まで検証するレビュー基盤 | [linear.app/reviews](https://linear.app/reviews) |
| **Signals** | Beta（Waitlist） | サポートや営業チャネルの顧客フィードバックを集約し、次に作るべきものを抽出 | [linear.app/signals](https://linear.app/signals) |
| **Autopilot** | Coming soon | Triage・Projects・Code review を手動フォローなしで進める既製ワークフロー | [linear.app/releases/2026](https://linear.app/releases/2026) |
| **Documents** | 提供中（12/3 公開） | 会社 Wiki からプロジェクト仕様まで統合。1 秒未満で開く Markdown 基盤と自動更新 | [linear.app/documents](https://linear.app/documents) |

## 注目の新発表を深掘り

### 1. Workbench（Beta）: 全エージェントを 1 画面に束ねるクラウド IDE

最も目を引く発表の 1 つが **[Linear Workbench](https://linear.app/workbench)** です。自社の Linear Code だけでなく、Codex・Cursor・Devin などの外部クラウドエージェントや自作エージェントも扱えます。さらに、手元のマシンで既存サブスクリプションのまま動くローカルエージェントまで 1 画面で起動・ステア・レビューできます。

セッションはすべて対応する Project 配下に整理されます。10 体のエージェントを並列稼働してもブラウザタブやターミナルが散らからず、レビュー待ちや判断待ちのセッションだけが強調表示されます。デスクトップ・Web・モバイル間でセッションを引き継ぎ、ライブプレビューやターミナルへの切り替えも行えます。

![Linear Workbench の仕組み](/images/linear-orbit-2026-report/01-workbench.png)

### 2. Review Agent（Beta）& Diffs: 製品意図と過去の決定まで見るレビュー

AI エージェントが大量の PR を生み出す時代に、コードレビューは最大のボトルネックになりつつあります。**[Linear Reviews](https://linear.app/reviews)** は GitHub / GitLab と双方向同期する高速な Diffs UI を備えています。大きな PR を設計の論理順に章立てする Guided Reviews や、iOS / Android で完結する Mobile Diffs も利用できます。

今回 Beta として大きく打ち出された **Review Agent** は、Issue やドキュメントを参照して次の 3 点を検証します。

- Product intent（仕様漏れや要件とのズレ）
- Past decisions（過去の意思決定の覆しや制約違反）
- Overlapping work（他チームが進めている作業との重複・衝突）

2026 年 11 月の公式ベンチマーク（顧客ワークスペースの 3,913 PR 対象）では、他社エージェントが見逃した指摘の **85%** を検出しました。指摘の **97%** が有効、**72%** がマージ前に修正されています。料金は Standard review が $0.98/回、Deep review が $2.60/回です。Reviews UI、Guided Reviews、Mobile Reviews は全有料プランに含まれます。

Linear 社内の公開データ（[Code review at Linear](https://linear.app/data/code-review)）でも、月間マージ PR 数は 1 月の 2,111 件から 10 月の 5,341 件（+153%）へ急増しました。全 PR をまずエージェントがレビューする運用へ移行した結果、第 2 の人間レビューなしで作成者が単独マージする割合は 2.5% から **53%** へ上昇しています。

![Linear Review Agent と Diffs の仕組み](/images/linear-orbit-2026-report/02-review-agent.png)

### 3. Signals（Beta）& Documents: 顧客の声から「腐らない仕様書」まで

**[Linear Signals](https://linear.app/signals)**（Beta / Waitlist）は、サポートや営業チャネルから届く社内外のフィードバックを集約し、「顧客がどこで詰まり、次に何を直すべきか」を見える化する入口です。

その受け皿となるのが、2026 年 12 月 3 日に公開された **[Linear Documents](https://linear.app/documents)** です。個人の非公開ドラフト、プロジェクト仕様、チーム手順、全社ハンドブックまでを 1 つに統合しました。ブロック型ではなく文章の流れを重視した Markdown エディタを採用し、1 秒未満で開きます。Linear 社内では Google Docs と Notion から約 8,000 件を移行済みです（[公式発表](https://linear.app/now/documents)）。

MCP 経由で Linear Agent や外部エージェントが直接読み書きできます。さらに Automations と組み合わせれば、計画変更や機能追加に合わせて仕様書を自動更新できます。

![Linear Signals と Documents の仕組み](/images/linear-orbit-2026-report/03-signals-documents.png)

### 4. Linear Code & Autopilot（Coming soon）: クラウド実装と自律運用

**[Linear Code](https://linear.app/code)**（旧 Coding Sessions）は、Issue の割り当てや Slack メンションを起点に隔離されたクラウド環境で実装・テスト・PR 作成まで進めるエージェントです。UI 変更時はクラウド上のブラウザで自動テストし、スクリーンショットや録画、ライブプレビューを添付します。2026 年 11 月には **BYOK（Bring Your Own Key）** にも対応しました。OpenAI・Anthropic・AWS Bedrock・Azure OpenAI などの既存 API キーを持ち込めます。

裏側の自動化層では、自然言語でカスタム設定できる **Automations（旧 Loops）** が 12 月 3 日に事前テスト用の Dry Runs を追加しました。さらに今回、Triage・Projects・Code review を手動フォローなしで進める既製ワークフロー **Autopilot** が Coming soon として予告されています。

![Linear Code と Autopilot の仕組み](/images/linear-orbit-2026-report/04-linear-code-autopilot.png)

## この発表が示す開発フローの変化（展望）

ここからは公式発表を踏まえた考察です。

2025 年は Cursor・Cline・Claude Code といった「個人のエディタやターミナルの中で AI がコードを書く」体験が急速に広がった年でした。一方で、仕様は Notion、議論は Slack、タスクは Jira や Linear、レビューは GitHub、本番監視は別ツールと、コンテキストがツールごとに分断される課題が残っていました。

Orbit 2026 で示された The new Linear は、その分断を **「コンテキスト層を Linear に集約し、外部エージェントも含めて束ねる」** アプローチで解消しようとしています。Workbench が他社クラウドエージェントやローカルエージェントを受け入れ、BYOK や MCP で既存投資を活かせる設計になっている点は現実的です。

もちろん、Workbench・Signals・Review Agent は Beta、Autopilot は Coming soon です。すべてを今すぐ本番導入できるわけではありません。まずは提供中の **Documents**、**Diffs / Mobile Diffs**、**Linear Code（BYOK）**、**Automations** から試しておくと、今後の正式展開へ乗りやすくなります。

## 公式リンク

- [Orbit (by Linear)](https://orbit.linear.app/)
- [Introducing the new Linear（発表ページ）](https://linear.app/releases/2026)
- [Introducing the new Linear（公式動画・YouTube）](https://www.youtube.com/watch?v=cqUgMrqNsog)
- [Linear Workbench](https://linear.app/workbench)
- [Linear Code](https://linear.app/code)
- [Linear Reviews](https://linear.app/reviews)
- [Linear Signals](https://linear.app/signals)
- [Linear Documents](https://linear.app/documents)
- [Issue tracking is dead（2026 年 3 月のビジョン記事）](https://linear.app/next)
- [Code review at Linear（社内データ記事）](https://linear.app/data/code-review)
