# Linear 本: 事前調査メモ

調査日: 2026-12-08。公式ページと公開情報を Web で取得して整理したもの。
「推論」と書いた箇所は解釈であり、ページに書かれた事実ではない。

## 1. Zenn の本はどういう構成が多いか

### 調べた本（ツール入門の人気本 8 冊）

| 本 | 章数 | 文字数（1 章平均） | 価格 | 画像のある章 |
|---|---|---|---|---|
| [Figma によるデザインシステム入門](https://zenn.dev/ignorant_kenji/books/introduction-to-design-systems) | 26 | 57,160（約 2,200） | 無料 | 22/26 |
| [サクッと始めるウェブデザイン【Figma】](https://zenn.dev/umi_mori/books/d1ea181264ebb3) | 14 | 21,081（約 1,500） | 無料 | 14/14 |
| [Notion ワークフロー](https://zenn.dev/mebiusbox/books/398ed0292589f0) | 21 | 38,153（約 1,800） | 無料 | 12/21 |
| [Obsidian使い方極め本](https://zenn.dev/ryu_takatsukasa/books/cbedb1338c1b71) | 48 | 111,471（約 2,300） | 800円（1〜10章無料） | 10/10（無料章） |
| [GitHub Actions 入門](https://zenn.dev/farstep/books/learn-github-actions) | 15 | 181,953（約 12,100） | 無料 | 10/15 |
| [0から分かる Claude Code 完全ガイド](https://zenn.dev/lv/books/f611cdfe8a6e1a) | 21 | 86,511（約 4,100） | 無料 | 7/21 |
| [Marp入門〜応用](https://zenn.dev/cota_hu/books/marp-beginner-advanced) | 41 | 58,169（約 1,400） | 無料 | 17/41 |
| [スクラム実践入門：理論と Jira チケット運用](https://zenn.dev/norman6464/books/scrum-basics) | 12 | 13,274（約 1,100） | 無料 | 3/12 |

数値は Zenn の公開 API（`/api/books/{slug}`、`/api/chapters/{id}`）から取得した。

### 共通している点

- 流れ: はじめに → 〇〇とは・導入 → 機能を 1 つずつ → 実践・応用 → まとめ
- 章数: 中央値は約 21 章。大半の本は 14〜26 章に収まる。
- 1 章の長さ: GUI ツールの本は 1 章あたり平均 1,100〜2,300 字。推論: 1 画面または 1 操作を 1 章にすると、この長さになる。
- 最初の章: 対象読者、この本で学ぶこと、本の構成を書く。前提条件、所要時間、「学ばないこと」まで書く本もある。
- 部の構成: 20 章を超える本は、扉の章を置いて 3〜4 部に分けることが多い（[estra 氏の振り返り](https://zenn.dev/estra/articles/zenn-book-making-impression)）。
- 用語集や FAQ を独立した章にした本は 0 冊。用語は「〇〇とは」の章や本文の中で説明している。「よくある失敗」の章を置く本はある。
- 画像: GUI ツールの本は、ほぼ全章にスクリーンショットがある。
- 最後の章: 振り返り、参考リンク、質問の受け付け先を書く。
- 有料の本: 冒頭の章を「購入判断の材料」として無料公開する例がある。Obsidian 本は 1〜10 章を無料にしている。

### 公式の仕様（[CLI ガイド](https://zenn.dev/zenn/articles/zenn-cli-guide)、[本の作り方](https://zenn.dev/zenn/books/how-to-create-book)）

- チャプターは最大 100 章。価格は 0 円、または 200〜5,000 円（100 円単位）。
- `free: true` のチャプターは、有料の本でも無料で読める。
- 目次の深さは `toc_depth` で指定する。表紙の推奨サイズは 500×700px。
- 公式の考え方は「細切れの情報は記事に、体系化された情報は本に」。

## 2. 日本語の Linear コンテンツの現状

### Zenn に Linear の本はない

- Zenn API で topic `linear` の本を検索すると 0 件だった（[API の結果](https://zenn.dev/api/books?topicname=linear)）。topic 自体のタグ付け数は 81。
- 全文検索でも、Linear を主題にした本は見つからなかった。
- **体系的な日本語の入門書が無い領域**と言える。

### 日本語ユーザーがつまずく点

| 不安・つまずき | 出典 |
|---|---|
| 日本語 UI がない。英語が読める前提になっている | [m0370](https://zenn.dev/m0370/articles/4e56fdbea75706)、[Qiita](https://qiita.com/mk9jira/items/4a7fdfd457b30c8efe0d) |
| 全社導入の説明会の後、「使い方が分からない」「画面の見方が分からない」という声が集中した | [ラッコ: Backlog→Linear](https://zenn.dev/rakko_inc/articles/backlog-to-linear-migration) |
| Cycle と Sprint の思想の違いに戸惑う（未完了タスクの扱い、Cooldown） | [dev_commune](https://zenn.dev/dev_commune/articles/edcd7ecf9b6f4a) |
| 用語の対応（Cycle はスプリント、Estimate は空欄だと 1 ポイント扱い） | [flier](https://zenn.dev/flierinc/articles/529997747ebb68) |
| Team と Project の設計、連休と Cycle の扱い | [ushibutatory（2021）](https://zenn.dev/ushibutatory/articles/6c5004cb82cbe6b28d75) |
| 非エンジニアが使いにくい（個人タスクやガントチャートが無い。「Issue は何日もかけてこなすものではない」） | [JADE](https://blog.ja.dev/entry/blog/2026/12/04/linear-is-not-asana-claude-code) |
| 料金と無料枠（250 件） | [remitaid](https://zenn.dev/remitaid/articles/62670ea05ca4fd) |

### まだ書かれていない領域（推論）

1. 用語の体系的な解説。Scrum、Jira、Backlog の用語と対応させたもの。
2. 英語 UI の読み方。画面の対訳と、日本語入力（IME）の注意点。
3. Jira や Backlog から移行する実務手順。
4. 基本機能を一通り学べる入門書。2025〜2026 年の記事は AI やエージェント連携に偏っている。

## 3. Linear 公式ドキュメント

- Docs: https://linear.app/docs
- The Linear Method: https://linear.app/method
- Changelog: https://linear.app/changelog
- 料金: https://linear.app/pricing

### 主要なページ

| 分野 | ページ |
|---|---|
| 入門 | [Start Guide](https://linear.app/docs/start-guide)、[Concepts](https://linear.app/docs/conceptual-model) |
| 組織 | [Workspaces](https://linear.app/docs/workspaces)、[Teams](https://linear.app/docs/teams)、[Members and roles](https://linear.app/docs/members-roles) |
| Issue | [Issues](https://linear.app/docs/creating-issues)、[Issue properties](https://linear.app/docs/issue-property)（ステータス、ラベル、優先度、見積もり）、[Sub-issues](https://linear.app/docs/parent-and-sub-issues) |
| 計画 | [Cycles](https://linear.app/docs/use-cycles)、[Projects](https://linear.app/docs/projects)、[Milestones](https://linear.app/docs/project-milestones)、[Initiatives](https://linear.app/docs/initiatives)、[Timeline](https://linear.app/docs/timeline) |
| 受付 | [Triage](https://linear.app/docs/triage)、[Linear Asks](https://linear.app/docs/linear-asks)、[Customer Requests](https://linear.app/docs/customer-requests) |
| 日々の作業 | [Inbox](https://linear.app/docs/inbox)、[Notifications](https://linear.app/docs/notifications)、[Custom Views](https://linear.app/docs/custom-views)、[Filters](https://linear.app/docs/filters)、[Preferences](https://linear.app/docs/account-preferences) |
| 連携 | [GitHub](https://linear.app/docs/github-integration)、[Slack](https://linear.app/docs/slack)、[Jira](https://linear.app/docs/jira) |
| 移行 | [Import Guide](https://linear.app/docs/import-issues)、[Jira importer](https://linear.app/docs/jira-to-linear) |
| 分析 | [Insights](https://linear.app/docs/insights)、[Dashboards](https://linear.app/docs/dashboards) |
| AI | [Linear Agent](https://linear.app/docs/linear-agent)、[Agents](https://linear.app/docs/agents-in-linear)、[MCP](https://linear.app/docs/mcp) |

古い URL（`/docs/estimates`、`/docs/labels`、`/docs/priority`、`/docs/keyboard-shortcuts`）は 404 になる。この内容は Issue properties のページにまとめられた。

### 日本語への対応状況

次の 4 点は、公式ドキュメント、changelog、ストアのページで確かめた事実。

- 個人設定（Preferences）に、UI の言語を選ぶ項目はない。changelog にも、日本語 UI を発表した記事は見つからなかった。
- 日本語入力（IME）まわりの修正は何度か入っている。
  - 2020-12: IME 入力の改善
  - 2025-12: コマンドメニューで変換中に操作が誤って発動する問題の修正
- 日付の表示は OS やブラウザのロケールに従う（2025-10 から）。
- 第三者が作った UI 翻訳の拡張機能がある（[Chrome 拡張](https://chromewebstore.google.com/detail/linear-in-your-language-t/iadjepkibljfmgjomobigajcegclfedc?hl=ja)、[GitHub](https://github.com/utabi/linear_japanese_translation)）。非公式のもの。

推論: UI は英語だけ。日本語で入力・表示することには実用上の問題はない。本の執筆前に、実際のワークスペースで確認する。

### プランの違い（https://linear.app/pricing）

| | Free | Basic | Business | Enterprise |
|---|---|---|---|---|
| 料金（年払い） | $0 | $10/人/月 | $16/人/月 | 個別見積もり |
| チーム数 | 2 | 5 | 無制限 | 無制限 |
| Issue 数 | 250 | 無制限 | 無制限 | 無制限 |

- Business 以上: Insights、Asks、Triage の自動化、プライベートチーム、ゲスト
- Enterprise: SAML/SCIM、監査ログ

## 4. Linear と Scrum/Jira の用語対応

| Linear | 近い用語 | 注意点 |
|---|---|---|
| Workspace | Jira のサイト | 1 組織で 1 つが推奨 |
| **Team** | Scrum チーム / **Jira の Project** | Jira importer は Jira の Project を Team に変換する |
| Issue | PBI / Story / Task | Linear Method はユーザーストーリーを「anti-pattern」としている |
| Sub-issue | Sub-task | Team と Priority は親から引き継ぐ。Label は引き継がない |
| **Project** | **Jira の Epic** | Jira の Project とは別物。Method は 1〜3 人・1〜3 週間の規模を推奨 |
| Milestone | Version / フェーズ | Project の中の段階 |
| Initiative | Jira の Initiative / Product Goal | 複数の Project を束ねる |
| **Cycle** | **Sprint** | リリースとは連動しない。Sprint Goal やセレモニーの機能はない。未完了の Issue は次の Cycle に自動で移る |
| Cooldown | （無し） | Cycle の間に置く休み期間。Shape Up に近い |
| Triage | （無し） | チーム外から来た Issue の受付箱。Accept / Decline / Duplicate / Snooze で処理する |
| Backlog | Product Backlog | Linear ではステータスの 1 つにすぎない。Method は Backlog を小さく保つことを推奨 |
| Estimate | Story Point | 尺度は Exponential / Fibonacci / Linear / T-shirt から選ぶ |
| Priority | Priority | No priority / Low / Medium / High / Urgent。独自の値は追加できない |
| Status | Workflow | カテゴリは Backlog / Unstarted / Started / Completed / Canceled で固定 |
| Views | フィルタ / ボード | 保存と共有ができる |
| Timeline | Roadmap | Project 単位で表示する |
| Insights / Capacity | Velocity | Capacity は直近 3 回の Cycle の平均から計算する |

出典は次のとおり。

- [Concepts](https://linear.app/docs/conceptual-model)、[Cycles](https://linear.app/docs/use-cycles)、[Jira importer](https://linear.app/docs/jira-to-linear)
- [Method intro](https://linear.app/method/introduction)、[Write issues not user stories](https://linear.app/method/write-issues-not-user-stories)、[Scope projects](https://linear.app/method/scope-projects)
- [Scrum Guide](https://scrumguides.org/scrum-guide.html)

### Linear Method と Scrum の違い（要旨）

- 「Create momentum – don't sprint」。スプリントで走り切るのではなく、勢いを保ち続けることを重視する。
- プロセスは最小限にし、ツールの自動化に任せる。Scrum のイベント（Planning、Daily、Review、Retro）や Sprint Goal は、必要ならツールの外で運用する（推論）。
- Scrum Guide 自体も、Story Point や Velocity を規定していない。そのため衝突しやすいのは、イベント、Sprint Goal、Backlog の扱いの 3 点（推論）。

## 未確認の事項（執筆前に確認する）

- 実際のワークスペースでの画面と UI 文言（スクリーンショットを撮るとき）
- GitHub 連携ページの詳細（取得に失敗した）
- Labels の階層、Estimate の各尺度の具体的な値（公式ページで再確認する）
- 第三者の拡張機能を本で紹介するかどうか

## 5. タイトルの調査（2026-12-08）

Zenn の公開 API で、いいね数の多い本 500 冊と記事 500 本を取得した。使ったのは `/api/books?order=alltime` と `/api/articles?order=alltime` で、5 ページずつ取った。タイトルの型ごとに、いいね数の中央値を比べた。

| タイトルの型 | 本の件数 | 本のいいね中央値（型あり / なし） |
|---|---|---|
| 「入門」を含む | 142/500 | 198 / 180 |
| 「完全ガイド」「完全版」「徹底」 | 13/500 | 575 / 182 |
| 「教科書」 | 9/500 | 442 / 184 |
| 「図解」「絵で」「わかる」 | 17/500 | 561 / 183 |
| 読者を明示（「初心者」「〜のための」「〜向け」） | 45/500 | 269 / 181 |
| 悩みを名指しする（「なぜ」「よくわからない」など） | 9/500 | 382 / 184 |
| 【】で括る | 71/500 | 195 / 182 |
| サブタイトル付き（「 - 」「―」「〜」「：」） | 54/500 | 175 / 191 |

- 本のタイトルの長さは中央値 24 字（25〜75 パーセンタイルで 17〜35 字）。
- いいね数がいちばん多い本は「実践 Docker - ソフトウェアエンジニアの「Docker よくわからない」を終わりにする本」（4,530）。ツールの入門本で上位にあるのは次の 3 冊。
  - 「初心者が絵で理解する Docker」（2,262）
  - 「Claude Code 完全ガイド - 入門から実践的なカスタマイズまで」（1,404）
  - 「Figma によるデザインシステム入門」（1,058）
- Linear の記事でいいねが多い 3 本:
  - 「Linearでタスク管理したら最高だった話」（130）
  - 「TechTrain、Linear導入しました」（80）
  - 「タスク管理にLinearを使ってみたらめちゃくちゃ良い体験だった」（74）

推論: 件数が少ない型（教科書 9 冊、悩みを名指し 9 冊）の中央値は、少数の人気本に引っ張られている。いいね数は題材（Docker、React など）の人気にも左右されるので、この表はタイトルの型の効果を示すものではない。読み取れるのは次の 2 点にとどめる。

- 「入門」は最も多い型で、検索されやすい語として残す価値がある。Zenn に Linear の本はまだないので、「Linear 入門」で探す人に見つかりやすい。
- 上位の本は、読者の悩み（「よくわからない」）や読者層（「初心者が」）をタイトルで名指ししている。

## 6. 執筆中に確かめた事実（2026-12-08）

本の下書き（books/linear101-book/）を書くときに、公式ドキュメントを開き直して確かめた。細かい事実は各章の本文と、章末の「公式ドキュメント」のリンクにある。ここには、2〜4 章の記述を直す点と、ページどうしの食い違いだけを残す。

2〜4 章の記述を直す点は次のとおり。

- Sub-issue は、Team と Priority に加えて Project も親から引き継ぐ。Cycle は active status で作ったときだけ引き継ぐ（[Sub-issues](https://linear.app/docs/parent-and-sub-issues)）。
- Free プランもメンバー数は無制限。ファイルのアップロードは 10MB まで（[Pricing](https://linear.app/pricing)）。
- Linear Agent、MCP、Triage は全プランに含まれる。Triage Intelligence、Triage rules、Linear Asks は Business 以上（[Pricing](https://linear.app/pricing)）。
- Initiative は全プランで使える。Initiative の保存済みビューは Enterprise のみ（[Initiatives](https://linear.app/docs/initiatives)）。
- 有料プランを解約したとき、Issue が 250 件を超えていると新しい Issue を作れない。データは消えない（[Billing and plans](https://linear.app/docs/billing-and-plans)）。
- Linear の importer に Backlog（ヌーラボ）用はない（[Import Guide](https://linear.app/docs/import-issues)）。

公式ページどうしの食い違いは次のとおり。本文には TODO を残した。

- Triage を有効にする場所: Triage のページは「Automations > Triage」、Teams のページは Workflows の欄。
- 重複として処理した Issue のステータス: Triage のページは Canceled の status type、Issue properties のページは Duplicate ステータス。
- ステータスの設定画面の名前が、ページによって `Issue statuses`、`Statuses`、`Issue statuses & automations` と違う。
- Migration guide は Trello 用の importer があると書くが、Import Guide の一覧に Trello はない。

次のページは取得できなかった。

- `/docs/configuring-workflows`、`/docs/workflows`、`/docs/issue-status` は 404。
