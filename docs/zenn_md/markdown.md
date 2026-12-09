# Zenn の Markdown 記法

通常の Markdown（見出し、リスト、表、引用、リンクなど）に加えて使える、Zenn 独自の記法。

## メッセージ

```md
:::message
補足メッセージ
:::

:::message alert
警告メッセージ
:::
```

## アコーディオン（折りたたみ）

```md
:::details タイトル
折りたたまれる内容
:::
```

入れ子にするときは、次のように外側のコロンを 1 つ増やす。

```md
::::details タイトル
:::message
入れ子の中身
:::
::::
```

## コードブロック

| 用途 | 書き方 |
|---|---|
| 言語を指定する | ` ```ts ` |
| ファイル名を表示する | ` ```ts:src/index.ts ` |
| diff | ` ```diff ts ` |
| diff とファイル名 | ` ```diff ts:src/index.ts ` |

diff では、行頭が `+`、`-`、`>`、`<`、半角スペースのどれでもない行はハイライトされない。

## 埋め込み

URL だけを書いた行は、リンクカードや埋め込みに変換される。前後に空行を入れておくと確実。

| 対象 | 記法 |
|---|---|
| リンクカード | URL だけの行、または `@[card](URL)` |
| X（Twitter） | ポストの URL だけの行。返信元を隠すには `URL?conversation=none` |
| YouTube | 動画の URL だけの行 |
| GitHub | ファイルの URL またはパーマリンク。行を指定するには `#L1-L3` か `#L3` |
| Gist | `@[gist](URL)`。ファイルを指定するには `?file=example.json` |
| CodePen | `@[codepen](URL)`。最初に開くタブは `?default-tab=html,css` |
| SpeakerDeck | `@[speakerdeck](スライドID)`。ページは `?slide=24` |
| SlideShare | `@[slideshare](key)` |
| Docswell | `@[docswell](URL)` |
| JSFiddle | `@[jsfiddle](URL)` |
| CodeSandbox | `@[codesandbox](embed 用 URL)` |
| StackBlitz | `@[stackblitz](embed 用 URL)` |
| Figma | `@[figma](共有リンク)` |
| blueprintUE | `@[blueprintue](URL)` |

URL に `_` が 2 つ以上含まれると、自動リンクが途中で切れることがある。そのときは `@[card](URL)` を使う（X の場合は `@[tweet](URL)`）。カードにせず普通のリンクにしたいときは `<URL>` と書く。

## 数式（KaTeX）

```md
インライン: $a \ne 0$

$$
e^{i\theta} = \cos\theta + i\sin\theta
$$
```

`$$` の前後には空行を入れる。

## 図（Mermaid）

`````````md
```mermaid
graph TB
    A[Start] --> B{Decision}
    B --> C[End]
```
`````````

- 1 ブロックは 2000 文字まで。`&` は 10 個まで。
- クリックイベントは使えない。

## 脚注

```md
本文に脚注を付ける[^1]。インラインでも書ける^[インラインの脚注]。

[^1]: 脚注の内容
```

## 画像

```md
![代替テキスト](/images/sample.png)
![](/images/sample.png =250x)      <!-- 横幅を px で指定 -->
*キャプション*                      <!-- 画像の次の行に書く -->
[![](/images/sample.png)](https://example.com)   <!-- 画像をリンクにする -->
```

画像ファイルの置き場所は [images.md](images.md) を参照。

## その他

- 公開されないコメント: `<!-- TODO: 追記する -->`（1 行だけ。複数行には対応していない）
- 改行には `<br>` も使える
- ````html-embed`（Beta）: HTML と CSS で作った図を表示できる。JS、リンク、フォームは使えない。高さは 500px 以内、1 ブロック 50KB 以内。
