# Linear 2026 年の新機能まとめ記事: 事前調査メモ

調査日: 2026-12-10。Linear 公式 Changelog、公式ブログ（Now）、公式ドキュメント、顧客事例ページをもとに整理した。事実（公式発表・公開データ）と推論（機能の組み合わせから描ける将来像）は章を分けて記述する。

## 1. 全体の背景と思想: The Linear Method と 2026 年の構造転換

### 原点: The Linear Method（Principles & Practices）

出典: [The Linear Method](https://linear.app/method)、[Principles & Practices](https://linear.app/method/introduction)

- 出発点: 「There is a lost art of building true quality software.」
- 8 つの原則（Principles）:
  - Build for the creators: 管理レポートより、作り手の生産性を優先する。
  - Purpose-built: 誰でも独自ワークフローを発明できる柔軟性はスケール時にカオスを生む。目的特化の設計がツールに重労働を任せる唯一の道である。
  - Create momentum – don't sprint: 期限へ追い込むスプリントではなく、Cycle で健全なリズムと勢いを保つ。
  - Meaningful direction: 日々の小さなタスクに埋もれず、Milestones・Projects・Initiatives で長期目標とつなぐ。
  - Aim for clarity: 独自用語を発明せず、プロジェクトはプロジェクトと呼ぶ。
  - Say no to busy work: ツールを維持するための「仕事のための仕事（work around work）」を排除・自動化する。
  - Simple first, then powerful: 小さく始められ、チーム拡大に合わせて強力になる設計。
  - Decide and move on: 常に最適解があるわけではない。決断して前へ進む。
- 主なプラクティス（Practices）:
  - ユーザーストーリーではなく軽量な Issue を小さく区切って書く（Write issues not user stories / Scope issues small）。
  - バックログを肥大化させない（Keep a manageable backlog: 重要な要望は必ず再浮上する）。
  - 短い仕様書で Why・What・How を共有する（Write project specs）。
  - 機能開発とバグ修正・ツール投資を同じ Cycle に混ぜる（Mix feature and quality work）。
  - 進捗は実際の Diff で測る（Measure progress with actual work）。

Linear の 2026 年の新機能群は思いつきの機能追加ではない。これら創業期からの原則を土台に、公式ブログで語られてきた 3 つの思想を 1 年かけて製品へ落とし込んだ結果だ。

### 思想 A: Self-driving SaaS（チャットボット後付けではなく自動運転へ）

出典: [Self-driving SaaS: When software runs itself](https://linear.app/now/self-driving-saas)

- 既存 SaaS にチャットボットを載せるだけでは「ボタン操作がプロンプトに変わっただけ」であり、人間が毎回システムを押し続ける古い働き方は変わらない。
- Linear が目指すのは、ソフトウェア自身が自律的に仕事を前に進める **Self-driving software** である。
- 自動運転車になぞらえた 3 段階の自律レベルを示している。
  1. アシスト段階（車線逸脱警報）: 担当チームやラベルの提案を出し、人間が採否を決める。
  2. 部分自律段階（アダプティブクルーズ）: ルールに基づきシステムが先に適用し、人間が修正・巻き戻しする。
  3. 完全自律段階: 一定条件の Issue はコーディングエージェントへ自動委譲して完結させ、人間は最終結果だけ確認する。
- ルーチン処理（振り分け・重複統合・議事録転記・ドキュメント保守・小バグ修正）を手放すことで、人間はユーザーと向き合い問題を発見する仕事へ集中できる。

### 思想 B: Output isn't design（出力の量産ではなく、問題理解と適合）

出典: [Design is more than code](https://linear.app/now/design-is-more-than-code)（2025 年 12 月）、[Output isn't design](https://linear.app/now/output-isn-t-design)（2026 年 4 月）

- AI は「それっぽい形（Output）」を一瞬で作れるが、デザインの難しさは形を作ることではなく「何が本当の問題か」を理解することにある。
- 建築家クリストファー・アレグザンダーの言葉を引用し、デザインを「形とコンテキスト（人間のニーズ・技術制約・相反する要件・エッジケース）の良い適合（Fit）を探すこと」と定義した。
- 「生成された形を、解決された問題と取り違えるリスク（The risk is mistaking generated form for solved problems）」に警鐘を鳴らしている。
- この問いがそのまま Orbit 2026 の中心テーマ（大量に作れる時代に良いものを作る条件）へ直結している。

### 思想 C: 「Issue tracking is dead」（ハンドオフからコンテキスト駆動へ）

2026 年 3 月 24 日、CEO の Karri Saarinen が「[Issue tracking is dead](https://linear.app/next)」を公開した。これが 2026 年に展開された一連の新機能の直接の起点になっている。

- 従来の Issue Tracker は、PM が要件を書きエンジニアへ引き渡す「ハンドオフモデル」のために設計されていた。
- AI コーディングエージェントの普及により、計画・実装・レビューの境界が圧縮されつつある。
- 2026 年 3 月時点の公表値では、エンタープライズワークスペースの 75% 以上にコーディングエージェントが導入されていた。直近 3 か月でエージェントの作業完了数は 5 倍に増え、新規 Issue の約 25% をエージェントが起票していた。
- Linear が目指す姿は「コンテキストを実行へ変える共有プロダクトシステム」である。顧客の要望、意思決定、ドキュメント、コード、エージェントを 1 つの場に集約し、人間とエージェントが共同で本番リリースまで進める。

### 2026 年 12 月の大型発表: 「The new Linear」

2026 年 12 月、[Introducing the new Linear](https://linear.app/releases/2026) として、これら一連の機能を統合した全体アーキテクチャ（Linear system）が発表された。トップページ（[linear.app](https://linear.app/)）も「Where your team plans, builds, and reviews software」へ刷新されている。

- 開発の 4 段階を **Intake → Plan → Build → Review** として再定義した。
- 共通土台（Shared foundation for context）として Teams・Documents・Initiatives・Projects・Issues を置く。
- その上で **Signals（Beta）**、**Documents**、**Workbench（Beta）**、**Linear Code**、**Review Agent（Beta）** が連動する。
- 裏側の自動化層には、カスタム設定の **Automations** がある。Triage・Projects・Code review 向けの既製ワークフローとして **Autopilot（Coming soon）** も予告された。

## 2. 2026 年の主な新機能の一覧（事実と出典）

| 機能カテゴリ | 主なリリース時期 | 概要 | 主な出典 |
|---|---|---|---|
| **Linear Agent / Skills / Code Intelligence** | 2026 年 3 月〜5 月 | ワークスペース横断のネイティブ AI エージェント。コード読解と手順の再利用 | [Issue tracking is dead](https://linear.app/next), [Code Intelligence](https://linear.app/now/code-intelligence-for-linear-agent) |
| **Linear Releases** | 2026 年 4 月 | CI/CD 連携による本番反映状況・バージョン・リリースノートの自動管理 | [Releases Docs](https://linear.app/docs/releases) |
| **Linear Reviews / Diffs & Mobile Diffs** | 2026 年 5 月〜11 月 | 内蔵の高速コードレビュー、Review Agent、Stacked PR、モバイル対応 | [Code review should be fast](https://linear.app/now/code-review-should-be-fast), [Linear Reviews](https://linear.app/reviews), [Mobile Diffs](https://linear.app/changelog/2026-11-04-mobile-diffs) |
| **Linear Code（Coding Sessions / BYOK）** | 2026 年 6 月〜11 月 | クラウド環境での実装・ブラウザテスト・PR 作成と BYOK 対応 | [Now Linear writes the code, too](https://linear.app/now/coding-sessions-for-linear-agent), [Linear Code](https://linear.app/code), [BYOK](https://linear.app/changelog/2026-11-12-bring-your-own-key) |
| **Automations（旧 Loops）** | 2026 年 7 月〜12 月 | 自然言語で定義する定期実行・イベント駆動のワークフローと Dry Run | [Introducing Automations](https://linear.app/now/introducing-loops), [Changelog 2026-12-03](https://linear.app/changelog) |
| **Linear Documents** | 2026 年 12 月 | 会社・チーム・プロジェクト単位のドキュメント基盤。自動更新に対応 | [Linear Documents](https://linear.app/now/documents), [Changelog 2026-12-03](https://linear.app/changelog/2026-12-03-linear-documents) |
| **Linear Workbench** | 2026 年 12 月発表（Beta） | Linear Code・外部クラウド・ローカルの各エージェントを束ねるクラウド IDE | [Linear Workbench](https://linear.app/workbench), [The new Linear](https://linear.app/releases/2026) |
| **Linear Signals** | 2026 年 12 月発表（Beta / Waitlist） | サポートや営業チャネルの顧客フィードバックを構造化し、開発計画へ接続 | [Linear Signals](https://linear.app/signals), [The new Linear](https://linear.app/releases/2026) |
| **Linear Autopilot** | 2026 年 12 月発表（Coming soon） | Triage・Projects・Code review 向けの既製自律ワークフロー | [linear.app](https://linear.app/), [The new Linear](https://linear.app/releases/2026) |
| **MCP・エコシステム・管理機能** | 2026 年 8 月〜12 月 | Team-scoped MCP、Figma MCP、Cursor Origin 同期、AI クレジット管理等 | [Linear Changelog](https://linear.app/changelog) |

## 3. 各機能の詳細仕様とできること

### 3.1 Linear Agent・Code Intelligence・Skills

- Linear Agent はデスクトップ（`Cmd + J`）、モバイル、コメント内の `@Linear`、Slack・Teams から呼び出せる（[Linear for Agents](https://linear.app/agents)）。
- Code Intelligence（2026 年 5 月）により、エージェントがソースコードを直接読んで仕様質問への回答やバグ原因の調査をする（[公式記事](https://linear.app/now/code-intelligence-for-linear-agent)）。
- Skills は繰り返し使う作業手順を保存し、チーム内で共有できる仕組みである。スラッシュコマンドでの手動呼び出しと、条件に応じた自動適用の両方に対応する（[Issue tracking is dead](https://linear.app/next)）。

### 3.2 Linear Code（Cloud Coding Sessions）

- Issue の割り当てや Slack / Teams からのメンションを起点に、隔離されたクラウド環境で調査・実装・テスト・PR 作成まで進める（[公式記事](https://linear.app/now/coding-sessions-for-linear-agent)）。
- セッションはチーム全体で共有され、誰でも途中参加して方針修正（ステア）や引き継ぎができる（[Linear Code](https://linear.app/code)）。
- Configurable Environments & Browser Testing（2026 年 8 月）では依存関係の自動セットアップと環境シークレット管理（9 月）に対応した。UI 変更時はクラウド上のブラウザで自動テストし、スクショ・録画・ライブプレビューを添付する（[Changelog 2026-08-20](https://linear.app/changelog/2026-08-20-coding-environments)）。
- Adaptive Routing（2026 年 9 月）でタスク難易度に応じたモデルの自動振り分けに対応した。オープンウェイトモデルも追加された（[Changelog 2026-09-24](https://linear.app/changelog/2026-09-24-new-controls-for-linear-coding-agent)）。
- Bring Your Own Key（BYOK、2026 年 11 月）では、主要プロバイダの API キーを持ち込める。対象は OpenAI・Anthropic・Bedrock・Azure・OpenRouter・Vercel など。モデル利用料はプロバイダへ直接課金され、サンドボックス実行時間のみ Linear AI クレジットを使う。全現行プランで利用できる（[Changelog 2026-11-12](https://linear.app/changelog/2026-11-12-bring-your-own-key)）。

### 3.3 Linear Reviews（Diffs・Review Agent・Mobile Diffs）

- Diffs & Guided Reviews（2026 年 5 月）は GitHub / GitLab と双方向同期する高速なレビュー UI である。フォーマット差分を除く構造差分と、大きな PR を設計の論理順に章立てする Guided Reviews を備える（[公式記事](https://linear.app/now/code-review-should-be-fast)）。
- Linear Review Agent は Issue やドキュメントを参照する。Product intent（製品意図）、Past decisions（過去の決定）、Overlapping work（他チームとの作業重複）まで検証する（[Linear Reviews](https://linear.app/reviews)）。
- 2026 年 11 月の公式ベンチマーク（顧客ワークスペースの 3,913 PR 対象）では、他社エージェントが見逃した指摘の 85% を検出した。指摘の 97% が有効、72% がマージ前に修正された。料金は Standard review が $0.98/回、Deep review が $2.60/回。UI・Guided Reviews・Mobile Reviews は全有料プランに含まれる（[Linear Reviews](https://linear.app/reviews)）。
- Stacked Pull Requests（2026 年 10 月）では、積み上げた PR をツリー表示する。CI・レビュー状況の一括確認とスタック単位のマージ確認に対応する（[Changelog 2026-10-08](https://linear.app/changelog/2026-10-08-stacked-pull-requests)）。
- Mobile Diffs（2026 年 11 月）は iOS / Android で Diff 閲覧、Guided Reviews、プレビュー確認に対応する。エージェントへの修正差し戻しや承認・マージまで完結する（[Changelog 2026-11-04](https://linear.app/changelog/2026-11-04-mobile-diffs)）。

### 3.4 Automations（旧 Loops）

- 2026 年 7 月に Loops として発表され、のちに Automations へ整理された。定期スケジュールやイベントを起点に、自然言語の指示でエージェントが判断・実行する。全プランで利用でき、実行時に AI クレジットを消費する（[公式記事](https://linear.app/now/introducing-loops)）。
- トリガーは Triage 投入や Initiative / Project / Cycle の変更に対応する。Slack の絵文字リアクションやプライベートチャンネル、GitHub、外部 Webhook、顧客・ドキュメント更新にも対応した（[10 月](https://linear.app/changelog/2026-10-22-slack-and-github-loops)、[12 月](https://linear.app/changelog)）。
- Automation Dry Runs（2026 年 12 月）では、実際に変更や外部投稿をする前にテスト実行で挙動と指示を確認できる。実行ごとの変更・送信一覧を見る Run history summaries も備える（[Changelog 2026-12-03](https://linear.app/changelog)）。

### 3.5 Linear Documents

- 2026 年 12 月 3 日にリリースされたドキュメント基盤である。個人の非公開ドラフト、プロジェクト仕様、チームホームのプロセス文書、ワークスペースホームの全社ハンドブックや Wiki を 1 つに統合した（[公式記事](https://linear.app/now/documents)）。
- ブロック型ではなく文章の流れを重視した Markdown ベースのエディタを採用し、1 秒未満で開く。全ドキュメントにバージョン履歴が付く。Linear 社内では Google Docs と Notion から約 8,000 件を移行した（[公式記事](https://linear.app/now/documents)）。
- MCP 経由で Linear Agent や外部エージェントが読み書きでき、既存ツールからの移行も Linear Agent で支援できる。Automations と組み合わせると、計画変更や機能追加に合わせてドキュメントを自動更新できる（[Changelog 2026-12-03](https://linear.app/changelog/2026-12-03-linear-documents)）。

### 3.6 Linear Workbench

- Linear Code だけでなく、Codex・Cursor・Devin などの外部クラウドエージェントや自作エージェントにも対応する。ローカルエージェントも含め 1 画面で起動・ステア・レビューできるクラウド IDE である（[Linear Workbench](https://linear.app/workbench)）。
- セッションは Project 配下に整理され、10 体のエージェントを並列稼働してもタブが散らからない。レビュー待ちや判断待ちだけが強調表示され、デスクトップ・Web・モバイル間でセッションを引き継げる（[Linear Workbench](https://linear.app/workbench)）。

### 3.7 Linear Releases

- 2026 年 4 月に導入された CI/CD 連携機能である。継続的デプロイ（continuous）とスケジュール型（scheduled）の 2 方式に対応し、モノレポ向けパスフィルタも備える（[Releases Docs](https://linear.app/docs/releases)）。
- リリース完了時に Issue ステータスを自動で完了へ遷移させ、Asks や Intercom 経由の顧客通知を本番反映のタイミングで動かせる。Linear Agent によるリリースノートや時系列 Changelog の自動生成にも対応する。Business（最大 15 パイプライン）と Enterprise（無制限）で利用できる（[Releases Docs](https://linear.app/docs/releases)）。

### 3.8 Linear Signals（Beta）と Autopilot（Coming soon）

- Linear Signals（Beta / Waitlist）は、サポートや営業チャネルから届く大量の顧客フィードバックを整理する機能である。「顧客が何を求めているか」を次の開発計画へ直接つなげる（[Linear Signals](https://linear.app/signals)）。
- Autopilot（Coming soon）は、Triage・Projects・Code review 向けにすぐ使える既製（Ready-made）の自律ワークフローとして予告された。自然言語で自作する Automations と対になる位置づけである（[linear.app](https://linear.app/)、[The new Linear](https://linear.app/releases/2026)）。

### 3.9 MCP・エコシステム・運用ガバナンス機能

- Team-scoped MCP access（2026 年 12 月）により、MCP 接続の読み書き権限を特定チームに限定できる（[Changelog 2026-12-03](https://linear.app/changelog)）。8 月には Enterprise-managed authorization for MCP も追加された。
- Figma MCP server 連携（2026 年 10 月）では、Linear Agent が Figma デザインを読み書きする。フレームから実装要件を起こしたり、Issue からデザイン案を作ったりできる（[Changelog 2026-10-22](https://linear.app/changelog)）。
- Cursor Origin sync（2026 年 10 月）は Cursor Origin の PR と Linear Issue を自動同期する（[Changelog 2026-10-22](https://linear.app/changelog)）。
- AI credit usage explorer & spend limits（2026 年 10 月）は、チームや機能ごとの消費量と単価を可視化する。上限設定にも対応する（[Changelog 2026-10-08](https://linear.app/changelog)）。
- Priority inbox（2026 年 9 月）は通知を Priority と Other に分け、急ぎのレビュー依頼が埋もれないようにする（[Changelog 2026-09-03](https://linear.app/changelog/2026-09-03-priority-inbox)）。
- Team initiatives（2026 年 8 月）と Team organization at scale（9 月）で、チーム単位のラベルや ID 管理を強化した（[Changelog](https://linear.app/changelog)）。

## 4. 公開されている実運用データと導入事例（事実）

### Linear 社内の開発データ（2026 年 1 月〜10 月）

出典: [Code review at Linear](https://linear.app/data/code-review)

- 月間マージ PR 数は 2,111 件（1 月）から 5,341 件（10 月）へ 153% 増加した。同期間の人間エンジニア数は 58 名から 71 名（+22%）にとどまり、1 人あたりの月間マージ PR 数は 36 件から 72 件へ倍増した。
- 人間作成 PR の変更行数の中央値は 47 行（1 月）から 108 行（7 月）へ倍増した。
- 現在は全 PR をまずエージェントがレビューし、作成者が自信を持てれば第 2 の人間レビューなしでマージする運用へ移行した。作成者単独でマージした割合は 1〜6 月の約 2.5% から 10 月には 53% へ上昇した。1 人あたりの人間レビュー依頼数も 6 月の 85 件から 10 月の 54 件へ減った。

### Cal.com のバグ自動修正パイプライン

出典: [How Cal.com automated bug fixing in Linear](https://linear.app/learn/workflows/cal)

- Triage に約 600 件の小さなバグが滞留していた状況を、Automations と Linear のクラウドコーディングエージェントで数週間以内にゼロへ解消した。
- 運用フローは次の 4 段階で構成される。
  1. 社内誰でも Slack の `#talk-to-linear` にスクショ付きで `@linear` メンションすると、Triage に Issue が起票される。
  2. 第 1 の Automation が複雑度を 1〜8 で採点し、低リスク案件（Fastlane 対象）かを判定する。
  3. クラウドコーディングエージェントが修正し、UI 変更なら Before/After スクショ付きで Draft PR を作って `#support` に通知する。
  4. 第 2 の Automation が CI 通過と AI レビュー指摘の解消を検証する。Fastlane 条件を満たせば自動マージ、それ以外は担当エンジニアが Linear 内でレビュー・マージする。

### Linear 社内の監視連動バグ修正と他社事例

- Linear 社内では Datadog 連携で不要な Feature Flag や失敗率 0.2% 超のバックグラウンドジョブを自動起票し、Automation がエージェントへ割り当てる。Feature Flag 削除はほぼ毎回 1 回で修正でき、複雑な障害も約 3 分の 1 は直接修正、残りは初期調査まで終えてエンジニアへ渡る（[公式記事](https://linear.app/now/linear-agent-bug-fix)）。2026 年 6 月時点で月間約 700 件の PR がエージェント経由でマージされている（[公式記事](https://linear.app/now/coding-sessions-for-linear-agent)）。
- Ramp は Linear API 上に内製エージェント `Inspect` を構築し、マージされる PR の 60% 以上を作成している。Coinbase は Agent SDK 上に `Forge` を構築し、Linear を「エージェントが作業前に状況を把握する起点」として使っている（[公式記事](https://linear.app/now/coding-sessions-for-linear-agent)）。

## 5. 各機能でできるユースケースと描ける夢（事実＋推論）

確認した公式機能・事例を踏まえた実践的なユースケースと、機能同士を組み合わせたときに描ける将来像（推論・展望）を整理する。

### ユースケース 1: 「気づいたら直す」を全社に広げる自律バグ修正ループ

- 組み合わせ: Slack / Datadog ＋ Automations ＋ Linear Code（Browser Testing）＋ Linear Reviews
- できること: CS・営業・PM が Slack に報告した不具合や監視アラートを、人間が仕分ける前にエージェントが調査・修正・スクショ検証し、PR まで自動で並べる。
- 描ける夢（展望）: 「優先度が低くて半年放置される小さな不満」がプロダクトから消える。エンジニアはサポート当番の再現確認から解放され、設計判断が必要な問題に集中できる。

### ユースケース 2: 仕様書・議事録・Wiki が「腐らない」開発環境

- 組み合わせ: Linear Documents ＋ Automations ＋ MCP ＋ Figma MCP
- できること: 計画変更や実装完了を検知して、Automation が機能一覧ドキュメントや仕様書を自動更新する。Figma フレームから実装要件を起こし、議事録のアクションアイテムをそのまま Issue 化できる。
- 描ける夢（展望）: 「Notion に仕様があるが実装とずれている」という課題が終わる。ドキュメントが人間の記録であると同時に、エージェントが参照し続ける「生きたコンテキスト層」になる。

### ユースケース 3: 「プロダクトの文脈を知る」AI レビューと移動中の開発指揮

- 組み合わせ: Linear Reviews（Review Agent / Guided Reviews / Stacked PRs）＋ Mobile Diffs ＋ Priority Inbox
- できること: PR の差分を「意図・過去の決定・他チームの作業重複」と突き合わせて AI が一次レビューし、人間には論理順に章立てされた Guided Reviews を見せる。急ぎの承認や差し戻しはスマホから完結する。
- 描ける夢（展望）: エージェントが大量の PR を生み出してもレビューが詰まらない。開発者は行単位のバグ探しではなく「この変更はプロダクトとして正しいか」という上位判断に時間を使える。

### ユースケース 4: 複数 AI エージェントを束ねる「開発の管制塔」

- 組み合わせ: Linear Workbench ＋ Linear Code（BYOK / Adaptive Routing）＋ 外部クラウド・ローカルエージェント
- できること: Project 配下に複数エージェントのセッションを並べ、クラウドとローカルの垣根なく進捗監視・ステア・ライブプレビューをする。BYOK と AI Credit Usage Explorer で既存契約の活用とコスト管理を両立できる。
- 描ける夢（展望）: ターミナルを 10 個開いて複数エージェントを回す個人芸から、チーム全員が同じ管制塔を見ながら並列稼働・途中交代できる「マルチプレイヤー型の並列開発」へ移行できる。

### ユースケース 5: 顧客の声から本番リリース・告知までの一気通貫（Self-driving SaaS）

- 組み合わせ: Linear Signals ＋ Linear Documents ＋ Automations ＋ Linear Code ＋ Linear Reviews ＋ Releases
- できること: 顧客要望（Signals）が優先度に反映され、仕様（Documents）、実装（Linear Code）、レビュー（Reviews）へつながる。CI/CD 連動の本番デプロイと同時に Issue 完了・リリースノート生成・顧客通知まで自動で回る。
- 描ける夢（展望）: Linear が提唱する「Self-driving SaaS」に近づく。ツール間のコピペ橋渡しが消え、人間の役割は「何を作るか（意図）」「出してよいか（判断）」「どんな手触りにするか（テイスト）」の 3 つへ純化していく。

### ユースケース 6: 部門をまたぐプロダクトオペレーションの自動化

- 組み合わせ: Automations（Project / Initiative / Customer / Document トリガー＋Slack 連携＋Dry Run）＋ Skills
- できること: スケジュールやスコープ変更が起きた瞬間に、影響を受ける他チームやマーケ担当へ Slack 通知し、ローンチ計画を更新する。機能要望から iOS / Android / Web 別の Issue を自動分割して振り分ける。
- 描ける夢（展望）: PdM の「調整・転記・リマインド」という定型運用が裏側で回り続ける。Dry Run で事前に挙動を確かめられるため、安全に自動化の範囲を広げられる。

## 6. 記事化の切り口案（著者へ確認したい点）

調査内容が広いため、Zenn 記事を書く前に次の点をすり合わせたい。

1. ターゲット読者: すでに Linear を使っている開発者・EM・PdM 向けか、Jira や GitHub Issues 利用者も含めるか。
2. 記事の粒度と本数: 2026 年の新機能全体を 1 本の総まとめ記事にするか、総論のあとに深掘り記事をシリーズ化するか。
3. 既存企画との棲み分け: `planning/articles/linear-orca-poteto` や `linear101-book` と重なる領域をどう位置づけるか。
4. 実体験・スクショの有無: 実際に試した画面や感想を入れられる機能があるか（なければ公式情報と公開事例ベースで構成する）。
