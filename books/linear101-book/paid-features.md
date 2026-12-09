---
title: "有料プランと追加機能のカタログ"
---

Linear の基本機能（Issue、Project、Cycle、Initiative、Triage、GitHub・Slack 連携など）は Free プランから使えます。プランを上げるタイミングは、たいてい「Issue の上限を超えたとき」か「開発チーム以外の依頼受付・分析・統制が必要になったとき」です。

| | **Free** | **Basic** | **Business** | **Enterprise** |
|---|---|---|---|---|
| 料金（年払い・1 人月額） | $0 | $10 | $16 | 個別見積もり |
| Team の数 | 2 | 5 | 無制限 | 無制限 |
| Issue の数 | 250 | 無制限 | 無制限 | 無制限 |
| ファイル上限 | 10MB まで | 無制限 | 無制限 | 無制限 |

メンバー数は全プラン無制限で、有料プランの料金は停止されていないユーザー数で決まります。

## Basic: チームの本番運用を始める

Free プランは Issue が 250 件まで、かつメンバー全員が Admin になります。**Basic** に上げると件数や容量の上限が外れ、Admin と Member のロールも分けられるため、日々の開発をそのまま本番運用へ乗せられます。

| 機能・変化 | できること |
|---|---|
| **Issue 数・ファイル容量の無制限化** | 件数制限を気にせず継続運用できる（Team は 5 つまで） |
| **Admin / Member のロール分離** | 設定を触れる管理者と通常メンバーを分けられる |

## Business: 社内の依頼窓口から分析まで一気通貫で回す

**Business** は、開発チーム内だけの管理から一歩進み、他部署からの依頼受付・Triage の自動化・数値による振り返りまで Linear 上で完結させるためのプランです。

Slack にバラバラと飛んでくるバグ報告や相談を **Linear Asks** で Triage に集め、**Triage Intelligence** や自動ルールで振り分けられます。さらに、進捗や成果を **Insights** で追えるようになります。開発者が手動の仕分けや進捗集計に取られていた時間を減らし、複数チームでの運用を回しやすくする機能群がここで揃います。

| 機能 | できること | 世界のチームでの使われ方 |
|---|---|---|
| **Linear Asks** | Linear を使っていない社内メンバーから Slack やメールで依頼を受け、Team の Triage へ流す | [Clay](https://linear.app/customers/clay) は社内のバグ報告をいったん Slack チャンネルに集め、Asks で 1 つの Team の Triage に流している |
| **Triage の自動化**（`Triage responsibility` / `Triage rules` / `Issue SLAs`） | Triage の当番を交代で回し、条件で自動振り分けし、対応期限（SLA）を管理する | [Scale](https://linear.app/customers/scale) は Team ごとに当番を交代で回し、SLA で対応期限を管理している |
| **Triage Intelligence** | AI が Triage の Issue を既存 Issue と照合し、Team・担当者・Label・重複候補を提案する | [Clay](https://linear.app/customers/clay) は提案を 300 件近く受け入れている |
| **Insights** | Issue の件数、見積もり合計、完了までの時間などを Team や Label ごとにグラフ化する | [Mercury](https://linear.app/customers/mercury) のインフラ部門はチームの取り組みと成果の把握に使っている |
| **Private teams** / **Guest** | メンバー以外に見えない非公開 Team と、招待された Team だけに入れるアカウント（通常と同料金） | — |
| **その他の追加機能** | GitHub リポジトリについて Linear Agent に質問できる **Code Intelligence**、**Sub-team**、Zendesk・Intercom 連携 | — |

![Triage Intelligence](/images/linear101-book/triage-intelligence.png)
*Triage Intelligence の重複提案。類似理由を示し Mark as duplicate できる（出典: Linear 公式ドキュメント）*

![Insights](/images/linear101-book/insights.png)
*Insights の分析画面。担当者やステータス別に Issue 件数や内訳をグラフと表で集計できる（出典: Linear 公式ドキュメント）*

<!-- TODO: 要確認 Private teams と Guest を使っている公式の顧客事例 -->

## Enterprise: 全社規模の統制と横断的な可視化

チーム数が増え、情シスや経営層が関わる規模になると必要になるのが **Enterprise** です。ID プロバイダーとつないで入退社時のアカウント管理やアクセス統制を自動化し、複数部門の状況を 1 画面で俯瞰できるようになります。

| 機能 | できること | 世界のチームでの使われ方 |
|---|---|---|
| **Dashboards** | 複数の Team や Project の Insights を 1 ページに並べて比較する | [Zalando](https://linear.app/customers/zalando) は移行前の試験導入で、リーダーが Dashboards とビューを見比べて同じ作業を多角的に確認した |
| **SAML / SCIM** | ID プロバイダーと連携し、SSO ログインやアカウントのプロビジョニングを自動化する | — |
| **Audit log** | 90 日分の操作履歴を記録する（Workspace owner のみ閲覧可） | — |
| **その他の追加機能** | **Sub-initiative**、IP アドレスによるアクセス制限 | — |

<!-- TODO: 要確認 SAML、SCIM、監査ログを使っている公式の顧客事例 -->

## AI 機能と AI クレジット: 整理から実装までエージェントに任せる

Linear の AI 機能の多くは Free プランから追加料金なしで使えます。チャットやコメントから **Linear Agent** に Issue の検索・要約・作成を頼め、**MCP サーバー**経由で Claude などからも Issue を読み書きできます。画面を開いて手で調べる手間を減らせるのが大きな変化です。

さらに **Cloud coding agent** や **Automations** を使うと、Issue の内容をもとにコードを書いて PR を作るところまでエージェントに任せられます。この 2 つだけ、Workspace 全体で共有する前払い残高の **AI クレジット**（$10 以上から購入、12 か月で失効）を消費します。

| 機能 | 使えるプラン | 費用 | 世界のチームでの使われ方 |
|---|---|---|---|
| **Linear Agent** | すべて | プラン内 | [Klaviyo](https://linear.app/customers/klaviyo) がプロダクト運用の定型作業にかかる時間を削減 |
| **MCP サーバー** | すべて | プラン内 | [Cars24](https://linear.app/customers/cars24) ではリーダーが Claude に組織全体の進捗を尋ね、Linear から答えを得ている |
| **外部エージェント連携** | すべて | プラン内（課金席に数えない） | [Coinbase](https://linear.app/customers/coinbase) は自社エージェント Forge を Slack・GitHub・Linear のどこからでも呼べるようにしている |
| **Triage Intelligence** / **Code Intelligence** | Business 以上 | プラン内 | 上記 Business の表を参照 |
| **Cloud coding agent** | すべて | AI クレジット | コードを書いて PR を作成する |
| **Automations** | すべて | AI クレジット | エージェントの作業を自動で実行する |

`Linear Agent` は 2026 年 3 月に発表された Linear 組み込みの AI エージェントです（[changelog](https://linear.app/changelog/2026-03-24-introducing-linear-agent)）。AI クレジットを使わない限り、追加費用はかかりません。

## 公式ドキュメント

- [Pricing](https://linear.app/pricing)
- [Billing and plans](https://linear.app/docs/billing-and-plans)
- [AI Credits](https://linear.app/docs/ai-credits)
- [Linear Asks](https://linear.app/docs/linear-asks)
- [Triage](https://linear.app/docs/triage)
- [Triage Intelligence](https://linear.app/docs/triage-intelligence)
- [Insights](https://linear.app/docs/insights)
- [Dashboards](https://linear.app/docs/dashboards)
- [Private teams](https://linear.app/docs/private-teams)
- [Members and roles](https://linear.app/docs/members-roles)
- [Code Intelligence](https://linear.app/docs/code-intelligence)
- [SAML](https://linear.app/docs/saml-and-access-control)
- [SCIM](https://linear.app/docs/scim)
- [Audit log](https://linear.app/docs/audit-log)
- [Linear Agent](https://linear.app/docs/linear-agent)
- [Agent platform](https://linear.app/docs/agents-in-linear)
- [MCP server](https://linear.app/docs/mcp)
- [Customers](https://linear.app/customers)
