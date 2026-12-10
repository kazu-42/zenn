# Orbit (by Linear) 2026 最速速報記事: 事前調査メモ

調査日: 2026-12-10。Linear 公式サイト、Orbit ページ、公式 YouTube 動画、各機能の公式ページをもとに整理した。事実（公式発表・公開データ）と推論（今後の変化・展望）は分けて扱う。

## 1. Orbit (by Linear) 2026 の開催概要

- イベント名: Orbit (by Linear)（[orbit.linear.app](https://orbit.linear.app/)）
- 開催日・場所: 2026 年 12 月 9 日（現地時間）、アメリカ・サンフランシスコ（Palace of Fine Arts）
- 中心テーマ: 「If we can produce more software than ever, what does it take to make it good?」
- 主な登壇者・セッション:
  - Linear 側: Karri Saarinen（CEO）、Tuomas Artman（CTO）、Maciek Pękala ほか
  - ゲスト: Carl Pei（Nothing CEO）、Will Larson、Kieran Klaassen（Runway）ほか
  - プログラム: Keynote、Demo（Diffs/Review 等）、Talk「Everything that hasn't changed」など。Panel「When the user is an agent」や Orbit Lab も実施

## 2. Orbit で発表された「The new Linear」6 大発表

2026 年 12 月 9 日の公式動画（[YouTube](https://www.youtube.com/watch?v=cqUgMrqNsog)）と発表ページ（[The new Linear](https://linear.app/releases/2026)）で、次の 6 つの柱が公開された。

| 機能 | 提供状況（2026-12-10 時点） | 公式説明・要点 | 出典 |
|---|---|---|---|
| **Workbench** | Beta | Linear Code・外部クラウド（Codex / Cursor / Devin 等）・ローカルエージェントを Project 配下で束ねるクラウド IDE。デスクトップ・Web・モバイル対応 | [linear.app/workbench](https://linear.app/workbench) |
| **Linear Code** | 提供中 | コンテキストをすでに知るクラウドコーディングエージェント。サンドボックス実行、ブラウザ自動テスト、ライブプレビュー、BYOK（11 月追加）に対応 | [linear.app/code](https://linear.app/code) |
| **Review Agent（Linear Reviews）** | Beta（UI / Guided / Mobile Diffs は提供中） | コードだけでなく製品意図・過去の意思決定・他チームとの作業重複まで検証。3,913 PR ベンチマークで他社見逃しの 85% 検出、97% 有効、72% 修正。Standard $0.98/回、Deep $2.60/回 | [linear.app/reviews](https://linear.app/reviews) |
| **Signals** | Beta（Waitlist） | サポートや営業チャネルなど社内外の顧客フィードバックを集約し、次に何を作るべきかを抽出 | [linear.app/signals](https://linear.app/signals) |
| **Autopilot** | Coming soon | Triage・Projects・Code review を手動フォローなしで進める既製ワークフロー。自然言語で自作する Automations（旧 Loops）と対になる | [linear.app](https://linear.app/), [linear.app/releases/2026](https://linear.app/releases/2026) |
| **Documents** | 提供中（12/3 リリース） | 会社 Wiki からプロジェクト仕様まで統合。1 秒未満で開く Markdown 基盤、MCP 経由のエージェント編集、Automation による自動更新に対応。社内 8,000 件を移行 | [linear.app/documents](https://linear.app/documents), [linear.app/now/documents](https://linear.app/now/documents) |

## 3. 全体構造と 2026 年の文脈

- 2026 年 3 月の「[Issue tracking is dead](https://linear.app/next)」で宣言した「ハンドオフからコンテキスト駆動へ」の集大成が、Orbit で発表された「The new Linear」である。
- トップページ（[linear.app](https://linear.app/)）も「Where your team plans, builds, and reviews software」へ刷新された。開発工程を **Intake → Plan → Build → Review** の 4 段階と共通土台、自動化層（Automations / Autopilot）で再定義している。
- 関連する直近の実データ:
  - Linear 社内では 1 月〜10 月で月間マージ PR 数が 2,111 件→5,341 件（+153%）へ増加した。AI 一次レビュー導入により第 2 の人間レビューなしの単独マージ比率が 2.5%→53% に達した（[Code review at Linear](https://linear.app/data/code-review)）。
  - Cal.com は Automations とクラウドコーディングエージェントで、Triage に滞留していた約 600 件のバグを数週間でゼロにした（[Cal.com 事例](https://linear.app/learn/workflows/cal)）。
