---
title: "Linear 年次カンファレンス「Orbit 2026」まとめ — 新発表「The new Linear」6 つの柱"
emoji: "🛰️"
type: "tech"
topics: ["linear", "ai", "aiagent", "開発生産性", "カンファレンス"]
published: true
---

2026 年 3 月の「[Issue tracking is dead](https://linear.app/next)」を起点に、Linear は Issue Tracker から「コンテキストを実行へ変える開発システム」へ構造転換してきました。その転換後初となる年次カンファレンス [Orbit](https://orbit.linear.app/) が 12 月 9 日（現地時間）にサンフランシスコで開かれると知り、個人的にも楽しみにしていました。

キーノートでは、その集大成となる [The new Linear](https://linear.app/releases/2026) が発表されました。

@[youtube](cqUgMrqNsog)

## Orbit 2026 の開催概要とテーマ

Orbit 2026 の中心テーマは「If we can produce more software than ever, what does it take to make it good?」です。大量のソフトウェアを作れる時代に、良いものを作る条件を問うテーマでした。Linear 創業者メンバーに加え、外部の経営者や開発者も登壇し、AI 時代の開発体制やコードレビューについて議論しました。

発表にあわせて公式サイト（[linear.app](https://linear.app/)）のタグラインも「Where your team plans, builds, and reviews software」へ刷新されています。開発の 4 段階を 1 つのシステムへ統合する構成です。

![The new Linear（Linear system）全体像](/images/linear-orbit-2026-report/the-new-linear-architecture.png)

## 発表された「The new Linear」6 つの柱

2026 年 12 月 10 日時点の提供状況です（出典: [The new Linear](https://linear.app/releases/2026)）。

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

[Linear Workbench](https://linear.app/workbench) は、複数エージェントの作業を 1 画面で起動・指示・レビューできるクラウド IDE です。自社の Linear Code だけでなく、Codex・Cursor・Devin などの外部クラウドエージェント、自作エージェント、手元のマシンで動くローカルエージェントまで扱えます。

セッションは対応する Project 配下に整理されます。10 体のエージェントを並列稼働してもタブやターミナルが散らからず、レビュー待ちや判断待ちのセッションだけが強調表示されます。デスクトップ・Web・モバイル間でセッションを引き継ぎ、ライブプレビューやターミナルへの切り替えも行えます。

![Linear Workbench の仕組み](/images/linear-orbit-2026-report/01-workbench.png)

### 2. Review Agent（Beta）& Diffs: 製品意図と過去の決定まで見るレビュー

[Linear Reviews](https://linear.app/reviews) は GitHub / GitLab と双方向同期する Diffs UI を備えています。大きな PR を設計の論理順に章立てする Guided Reviews や、iOS / Android で完結する Mobile Diffs も利用できます。

今回 Beta として打ち出された Review Agent は、Issue やドキュメントを参照して次の 3 点を検証します。

- Product intent（仕様漏れや要件とのズレ）
- Past decisions（過去の意思決定の覆しや制約違反）
- Overlapping work（他チームが進めている作業との重複・衝突）

2026 年 11 月の公式ベンチマーク（顧客ワークスペースの 3,913 PR 対象）では、他社エージェントが見逃した指摘の **85%** を検出し、**97%** が有効、**72%** がマージ前に修正されました。Linear 社内（[Code review at Linear](https://linear.app/data/code-review)）でも 1 月〜10 月で月間マージ PR 数が 2,111 件から 5,341 件（+153%）へ増えています。AI 一次レビュー導入後、作成者が単独マージする割合は 2.5% から **53%** へ上昇しました。

![Linear Review Agent と Diffs の仕組み](/images/linear-orbit-2026-report/02-review-agent.png)

### 3. Signals（Beta）& Documents: 顧客の声から「腐らない仕様書」まで

[Linear Signals](https://linear.app/signals)（Beta / Waitlist）は、サポートや営業チャネルから届く社内外のフィードバックを集約し、顧客がどこで詰まり、次に何を直すべきかを見える化する入口です。

2026 年 12 月 3 日に公開された [Linear Documents](https://linear.app/documents) は、個人の非公開ドラフトからプロジェクト仕様、チーム手順、全社ハンドブックまでを 1 つに統合しました。1 秒未満で開く Markdown エディタを採用し、Linear 社内では Google Docs と Notion から約 8,000 件を移行済みです（[公式発表](https://linear.app/now/documents)）。MCP 経由でエージェントが読み書きでき、Automations を使えば計画変更に合わせて仕様書を自動更新できます。

![Linear Signals と Documents の仕組み](/images/linear-orbit-2026-report/03-signals-documents.png)

### 4. Linear Code & Autopilot（Coming soon）: クラウド実装と自律運用

[Linear Code](https://linear.app/code) は、Issue の割り当てや Slack メンションを起点に、隔離されたクラウド環境で実装・テスト・PR 作成まで進めるエージェントです。UI 変更時はクラウド上のブラウザで自動テストし、スクリーンショットや録画、ライブプレビューを添付します。BYOK（Bring Your Own Key）にも対応し、OpenAI や Anthropic などの既存 API キーを持ち込めます。

裏側の自動化層には、自然言語で組める Automations があります。さらに、Triage・Projects・Code review を手動フォローなしで進める既製ワークフロー Autopilot（Coming soon）も予告されました。

![Linear Code と Autopilot の仕組み](/images/linear-orbit-2026-report/04-linear-code-autopilot.png)

## この発表が示す開発フローの変化

2025 年は Cursor・Cline・Claude Code のように、個人のエディタやターミナルの中で AI がコードを書く体験が広がりました。一方で、仕様は Notion、議論は Slack、タスクは Issue Tracker、レビューは GitHub と、コンテキストがツールごとに分断される状態が残っていました。

Orbit 2026 で Linear が示したのは、そのコンテキスト層を Linear に集約し、他社クラウドやローカルのエージェントまで 1 画面で束ねる方向性です。Workbench・Signals・Review Agent は Beta、Autopilot は Coming soon ですが、開発基盤への転換を示す節目です。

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
