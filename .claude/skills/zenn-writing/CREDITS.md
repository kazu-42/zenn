# クレジット

このスキルは、次のスキルと文献の考え方を組み合わせて作った。文言はすべてこのリポジトリ向けに日本語で書き直しており、元の文章を長く引き写した箇所はない。型の名前や短い例文の一部（「〜と言えるでしょう」「時間を溶かす」のような語句）は、元のスキルの例を参考にしている。どれも取り込んだのは考え方と分類で、元のスクリプトやファイルは同梱していない。

## MIT ライセンスのスキル

以下はいずれも MIT ライセンス。著作権表示は各リポジトリの LICENSE から写した。MIT ライセンスの全文は各リポジトリの LICENSE を参照。

### nanaism/yomiyasu

- URL: https://github.com/nanaism/yomiyasu
- ライセンス: MIT。Copyright (c) 2026 nanaism
- 取り入れたもの: 意味を保つための確認（主張、比重、確信の度合い、文の働き）、言い直しテストの 6 点と「通らなければ原文を残す」という扱い、AI っぽい語彙と構文の分類（比喩の動詞、直訳の構文、大げさな熟語、意味のあいまいな語、定型の前置きと結び、AI への指示の残り、間を作るだけの読点）、誤解を正す打ち消しは残すという区別、技術記事で残してよい書き方（対象読者の案内など）の考え方。
- 下敷きにした箇所: checklist.md の言い直しテスト、patterns.md の S1、S11、C2、R6、V3〜V6。

### coji/natural-japanese

- URL: https://github.com/coji/natural-japanese
- ライセンス: MIT。Copyright (c) 2026 coji
- 取り入れたもの: 「元にない内容を足さない」を最上位に置く構成と、確信の度合いを変えることも「足す」に含める考え方、打ち消しの 3 分類（誰も言っていないことの否定、言い直し、中身のある打ち消し）、演出の言葉は削るだけで外すという直し方、箇条書きで因果を切らない、見出しと構成の直しは理由があるときだけ、手作業での点検（直した原稿にだけある数値や固有名詞を元の原稿で探す）、書き換えずに採点する診断の考え方。
- 下敷きにした箇所: SKILL.md の「守ること」、patterns.md の S2、F5、checklist.md の 5 節。

### iKora128/stop-ai-slop-jp

- URL: https://github.com/iKora128/stop-ai-slop-jp
- ライセンス: MIT。Copyright (c) 2026 Daichi Nagashima
- 取り入れたもの: AI 臭の原因は書き手の不在だという見方、物に人の動作をさせる文（false agency）、命題型の見出し、全方位肯定、ムラの欠如、横文字の比喩と過剰なカタカナ、記号の残骸、5 軸で採点して合計 35/50 を下回ったら書き直すという基準、直す順番（立場と主体から先に、記号は最後）。
- 下敷きにした箇所: SKILL.md の原則 3 と原則の並び順、patterns.md の S8、S9、S13、R2、V7、F7、F8、checklist.md の採点（軸は技術記事向けに組み替えた）。

### gonta223/humanizer-ja

- URL: https://github.com/gonta223/humanizer-ja
- ライセンス: MIT。Copyright (c) 2025 Siqi Chen (original: blader/humanizer)、Copyright (c) 2026 SuguruKun_ai (Japanese version: humanizer-ja)
- 取り入れたもの: 日本語に固有の型（「〜することができます」、主語の過剰な明示、敬語の均一さ、全角ダッシュ）、太字とコロンの箇条書き、300 字に満たない節に小見出しを立てない目安、冒頭と結びの定型の確認。
- 下敷きにした箇所: patterns.md の R7、F1、F3、F4、V3。
- 採らなかったもの: 体験や意見を書き足して「声」を入れる助言。このリポジトリでは書き手から聞いていない体験を書かない。

### blader/humanizer

- URL: https://github.com/blader/humanizer
- ライセンス: MIT。Copyright (c) 2025 Siqi Chen
- 取り入れたもの: 型を系統（演出、型どおりのリズム、誇張と借りた権威、型どおりの書式、チャットの名残、読み手のずれ）に分けて強い順に並べる構成、「残す文はどれも、読み手がまだ持っていない情報を足す」という基準、1 回で直す強い型と、ほかの型と重なったときだけ直す弱い型の区別、見出しを言い直すだけの 1 行、文書自体の説明、知識の限界の言い訳、直さないもの（引用、固有名詞、書き手の具体的な細部や迷い）。
- 元の出典: Wikipedia の WikiProject AI Cleanup による「Signs of AI writing」（https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing ）。
- 下敷きにした箇所: patterns.md の系統分けと冒頭の説明、S4〜S7、S10、A1、A6、M2、M6、C1、C4、「直さないもの」。

### petergyang/no-ai-slop

- URL: https://github.com/petergyang/no-ai-slop
- ライセンス: MIT。Copyright (c) 2026 Peter Yang
- 取り入れたもの: 書き直し（Edit）と指摘のみ（Detect）の 2 つの仕事の分け方、指摘のみでは書き直さず AI が書いたかどうかも判定しないこと、最小限の直しと「変更点」の報告、書き手の声と癖を残すこと、持ち運びテスト（別の会社や製品にそのまま移せる文は中身がない）、具体的な事実を一般的な重要性にぼかさないこと、統計や出典を作らないこと。
- 下敷きにした箇所: SKILL.md のモード、checklist.md の持ち運びテスト、patterns.md の M5。

## そのほかの資料

### anthropics/skills の doc-coauthoring

- URL: https://github.com/anthropics/skills/tree/main/skills/doc-coauthoring
- ライセンス: リポジトリの README では多くのスキルが Apache 2.0 とされている。このスキルのディレクトリに個別の LICENSE ファイルは見当たらなかった（2026-12-08 時点）。
- 取り入れたもの: 文脈を集める、構成を固めてから書く、会話の文脈を持たない新しいサブエージェントに読ませて確かめる（読み手が聞きそうな質問を先に作り、答えさせ、曖昧さ、前提、矛盾を挙げさせる）という工程。文言は使っていない。
- 下敷きにした箇所: SKILL.md の「チャプターを書く手順」の 1〜2 と 7、checklist.md の「読み手テストの頼み方」。

### Vercel の Writing Guidelines

- URL: https://github.com/vercel-labs/writing-guidelines （スキルとしての配布は https://github.com/vercel-labs/agent-skills の skills/writing-guidelines）
- ライセンス: MIT。Copyright (c) 2026 Vercel Labs
- 取り入れたもの: ページの種類を宣言する（Vercel の分類はチュートリアル、ハウツー、リファレンス、概念、トラブルシューティング、ランディング。ここでは 4 つに絞った）、1 ページに 1 つの役割、題名を読み手の問いの形にする、読み手に圧をかける語（easy、simple、just など）を避ける、あいまいな量を数や具体的な主張に置き換える、コードブロックの言語名と地の文での説明、リンクの文字列をリンク先の名前にする。
- 採らなかったもの: 太字の用語とコロンで始める箇条書きを推奨する規則。日本語の技術記事では AI っぽさの目印になるため、逆の扱いにした（patterns.md の F1）。
- 下敷きにした箇所: SKILL.md の原則 1 と 8、patterns.md の A2、M1、M4、zenn-article.md の「記事と本のチャプターの違い」「コードブロック」「リンクと出典」。

### 木下是雄『理科系の作文技術』（中公新書、1981）

- 取り入れたもの: 段落の頭にその段落の要旨を書く文（トピックセンテンス）を置くこと、事実と意見を区別して書くこと、結論を先に書くこと、はっきり言えることは言い切ること。
- 下敷きにした箇所: SKILL.md の「守ること」5 と原則 5、checklist.md の 2 節と 5 節、zenn-article.md の「本文の文体」。
