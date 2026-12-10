---
title: "Linear の思想と哲学"
emoji: "🧭"
type: "idea"
topics: ["linear", "ai", "プロダクト開発", "ソフトウェア設計", "デザイン"]
published: true
---

2026 年 12 月の [Orbit 2026](https://orbit.linear.app/) で「[The new Linear](https://linear.app/releases/2026)」が発表され、Linear は Issue Tracker から AI 時代の統合開発システムへ大きく姿を変えました。一見すると急激な方針転換に見えます。けれど創業時から掲げている **[The Linear Method](https://linear.app/method)** を読み返すと、根底の哲学は 1 ミリもブレていないことが分かります。

## 原点: The Linear Method が掲げる 8 つの原則

The Linear Method の冒頭には「There is a lost art of building true quality software」とあります。良質なソフトウェアをつくる失われた技を取り戻す、という宣言です。Linear の設計は、次の 8 つの原則（[Principles & Practices](https://linear.app/method/introduction)）を土台にしています。

| 原則（Principles） | 要点 |
|---|---|
| **Build for the creators** | 管理者のレポートではなく、実際にものを作る人の生産性を最優先する |
| **Purpose-built** | 自由にカスタマイズできる柔軟性より、目的特化の構造でツールに重労働を任せる |
| **Create momentum – don't sprint** | 期限へ追い込むスプリントではなく、Cycle で健全なリズムと勢いを保つ |
| **Meaningful direction** | 日々の小さなタスクに埋もれず、Project や Initiative で長期目標とつなぐ |
| **Aim for clarity** | 独自用語を発明しない。プロジェクトはそのままプロジェクトと呼ぶ |
| **Say no to busy work** | 「仕事のための仕事（work around work）」を排除・自動化する |
| **Simple first, then powerful** | 小さく始められ、チームの拡大に合わせて強力になる設計にする |
| **Decide and move on** | 常に最善の正解があるわけではない。決断して前へ進む |

なかでも Linear の思想が最も鋭く表れているのが、次の 4 つです。

### 1. Build for the creators（管理ではなく作り手のために）

従来のプロジェクト管理ツールは、管理職が整った進捗レポートを作るために最適化されがちでした。たとえば、マネージャーが進捗を把握するために、エンジニアが毎日チケットのステータスや項目を丁寧に書き換えて共有する。こうした「仕事のための仕事」を Linear は嫌います。

Linear が最優先に置いたのは「作り手が気持ちよく手を動かし続けられること」です。管理のための入力を強いるのではなく、開発の流れを邪魔しない速度と操作感に振り切っています。

### 2. Purpose-built（過度な柔軟性はカオスを生む）

「どんなチームにも合わせて自由にカスタマイズできます」というツールは、一見すると親切に思えます。ところがチームが大きくなるにつれ、チームごとに独自のステータスやカスタムフィールド、独自ルールが乱立し、誰も全体を追えないカオスが生まれます。

Linear はあえて「ソフトウェア開発に特化した、意見のある構造」を選びました。ツール側が明確な型を持つことで初めて、重労働をソフトウェアへ任せられるという考えです。

自分は Jira を前職や副業先で何度も使ったことがありますが、100 チームあれば 100 通りの使い方があります。一方、Linear はどこのチームに行ってもおよそ似た使い方をしており、独自の運用を作り込んでいる会社は少ないイメージがあります。

### 3. Create momentum – don't sprint（追い込まず、勢いを保つ）

Linear にはスプリントがありません。代わりにあるのが Cycle です。

スプリントは締め切りに向けて無理に追い込みやすく、終わらないタスクの帳尻合わせや振り返り疲れを生みやすい仕組みです。Cycle は 2 週間などの一定リズムで優先度と担当を決め、未完了の Issue はそのまま次の Cycle へ自動で繰り越します。全力疾走ではなく、健全な勢い（Momentum）を保つための設計です。

### 4. Say no to busy work（ツールが人間のために働く）

チケットの転記、重複バグの手動マージ、PR マージ後のステータス更新、ツールの設定メンテナンス。こうした「仕事のための仕事（work around work）」を徹底的に排除します。

人間がツールに合わせて動くのではなく、ツールが裏側で人間のために働くべきです。この原則が、のちの AI 時代の自動化へそのままつながっていきます。

## 原則を現場へ落とすプラクティス

The Linear Method は理念だけで終わらず、現場の具体的な開発習慣（Practices）まで踏み込んでいます。

- バックログを抱え込まない（Keep a manageable backlog）: 何百件もの未着手の要望を永遠に保管しない。本当に重要な要望は必ずまた上がってくる。バックログを小さく保つほうが、計画や意思決定は速くなる。
- 小さく区切り、実際の Diff で測る（Scope issues small / Measure with actual work）: 何週間も終わらない巨大なタスクは進捗が見えない。Issue を小さく分割し、口頭報告ではなくコードやデザインの差分（Diff）で完了を測る。
- 短い仕様書で方向を揃える（Write project specs）: 長大なドキュメントは書かれた瞬間に読まれなくなる。Why・What・How を短く書き、チーム全員が同じ問題を見ている状態を作る。
- 機能開発と品質改善を混ぜる（Mix feature and quality work）: バグ修正や開発ツールの改善を「余裕ができたらやる」と別枠に逃がさない。最初から通常の Cycle の中に組み込む。

## 2026 年の大変革 — 形は変わったが、哲学は変わっていない

2026 年、Linear は AI エージェント時代に合わせて大きく姿を変えました。3 月に「[Issue tracking is dead](https://linear.app/next)」、4 月に「[Output isn't design](https://linear.app/now/output-isn-t-design)」を公開し、「[Self-driving SaaS](https://linear.app/now/self-driving-saas)」の構想を推し進めています。12 月の [The new Linear](https://linear.app/releases/2026) ではついに Issue Tracker の枠を超えました（機能詳細は [Orbit 2026 まとめ](https://zenn.dev/kazu_42/articles/linear-orbit-2026-report) を参照）。

一見すると別物へのピボットに見えます。しかし創業期の原則と並べてみると、芯は 1 本の線でつながっています。

| 創業期の原則（The Linear Method） | 2026 年の思想への拡張 |
|---|---|
| **Say no to busy work**（「仕事のための仕事」をなくす） | **Self-driving SaaS**（チャットボット後付けを否定し、ソフトウェアが自律的に進める） |
| **Purpose-built / Meaningful direction**（明確な構造で方向を揃える） | **Issue tracking is dead**（引き渡しをやめ、人間とエージェントが共有するコンテキスト基盤へ） |
| **Build for the creators / Understand your users**（作り手中心・顧客理解・Diff で測る） | **Output isn't design**（AI による形の量産ではなく、問題理解と適合に時間を使う） |

![Linear の 3 つの思想と 2026 年の製品群のつながり](/images/linear-philosophy/philosophy-to-system.png)

### 「仕事のための仕事」の排除は、Self-driving SaaS へ

`Say no to busy work` を AI 時代に突き詰めたのが Self-driving SaaS です。既存ツールの横にチャットボットを載せても、人間が毎回「これを要約して」「あれを振り分けて」とプロンプトを打ち続けるなら、ボタン操作が文字入力に変わっただけ。自動運転車のように提案・部分自律・完全自律の段階でツール自身が仕事を前へ進めることで、初めて人間はルーチンから解放されます。

### 「明確な構造」は、共有コンテキスト基盤へ

`Purpose-built` と `Meaningful direction` の延長にあるのが Issue tracking is dead です。PM が要件を固め、チケットを切ってエンジニアへ投げる「引き渡し（ハンドオフ）モデル」は、エンジニアの時間が希少だった時代の産物でした。

AI エージェントは読心術師ではありません。顧客の声、過去の意思決定、仕様、コードを整理した場があって初めて動きます。型のある共有コンテキスト基盤そのものが、AI 時代には実行の土台になります。

### 「良質なソフトウェアづくり」は、Output isn't design へ

創業時からの「良質なソフトウェアをつくる」という執念が、AI 時代の問いとして表れたのが Output isn't design です。AI は見た目が整った UI やコード（Output）を一瞬で量産できます。しかし実際に触ると脆く、細部の判断が詰め切れていないプロダクトが増えていると Linear は指摘します。

デザインの本質は形を出すことではなく、問題とコンテキストの適合（Fit）を探すことです。Orbit 2026 のテーマ「If we can produce more software than ever, what does it take to make it good?」も同じです。

ツールやワークフローの形は、2026 年の AI 時代に合わせて大きく変わりました。それでも「余計な手続きを取り除き、作り手が意図・判断・品質に集中する」という哲学は、創業時の The Linear Method から変わっていません。

## 公式ドキュメント・参考リンク

- [The Linear Method](https://linear.app/method)
- [Principles & Practices（The Linear Method）](https://linear.app/method/introduction)
- [Self-driving SaaS: When software runs itself](https://linear.app/now/self-driving-saas)
- [Issue tracking is dead](https://linear.app/next)
- [Output isn't design](https://linear.app/now/output-isn-t-design)
- [Design is more than code](https://linear.app/now/design-is-more-than-code)
- [Introducing the new Linear](https://linear.app/releases/2026)
- [Linear 年次カンファレンス「Orbit 2026」まとめ（自記事）](https://zenn.dev/kazu_42/articles/linear-orbit-2026-report)
