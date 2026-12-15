# #670 ラベルの数式の `\mathbf`・`\boldsymbol`・`\mathcal`

## 背景

論文の図では、ベクトルや行列を太字（`\mathbf{x}`、`\boldsymbol{\theta}`）で、集合やグラフを `\mathcal{G}` で書く。ラベルの数式（`src/core/label/math.ts`、§6.24）はこれらを未知のコマンドとして `component/invalid-math` にしていた。そのため TriCL の例は `\mathit{…}` で代用していて、#420 のベンチマークでも足りない機能として記録されていた。

## フォントの収録（調査）

同梱の `assets/fonts/stix-two/STIXTwoMath-Regular.ttf`（v2.13）の `cmap` を、リポジトリの `loadFontMetrics()`（`src/lint/metrics.ts`）で引いて確かめた。

| 範囲 | 符号位置 | 結果 |
| --- | --- | --- |
| 太字 A–Z / a–z | U+1D400–1D433 | すべてある |
| 太字斜体 A–Z / a–z | U+1D468–1D49B | すべてある |
| スクリプト A–Z | U+1D49C–1D4B5 | Unicode の穴 8 文字（B E F H I L M R）以外はある。穴の文字は Letterlike Symbols の ℬ ℰ ℱ ℋ ℐ ℒ ℳ ℛ（U+212C 等）にあり、これもすべてある |
| 太字の数字 | U+1D7CE–1D7D7 | すべてある |
| 太字のギリシャ文字（大文字・小文字・ϵ ϑ ϰ ϕ ϱ ϖ） | U+1D6A8–1D6E1 | すべてある |
| 太字斜体のギリシャ文字 | U+1D71C–1D755 | すべてある |

スクリプトの字形は STIX Two Math の既定（`ss` なし）で、TeX の `\mathcal` に近い chancery 形（筆記体の飾りの少ない形）である。描いて確かめた。

## 決定

- **描き方（判断: 新しいフォントを足さず、文字を写像する）**: `\mathbf{…}`・`\boldsymbol{…}`・`\bm{…}`・`\mathcal{…}` の中の文字を Unicode の Mathematical Alphanumeric Symbols（𝐖 𝜽 𝒢 …）に置き換え、立体の数式フォント（`math` = STIX Two Math）の run として描く。字形の太さと傾きは符号位置そのものが持つ。配布物の大きさは変わらない。
  - `\mathbf`: 立体の太字。ラテン文字（U+1D400〜）、数字（U+1D7CE〜）、大文字のギリシャ文字（U+1D6A8〜）。
  - `\boldsymbol` と `\bm`（同じもの）: 各文字の既定の形のまま太字にする（TeX の `\boldsymbol` と同じ）。ラテン文字と小文字のギリシャ文字（`\varepsilon` 等の異体を含む）は太字斜体（U+1D468〜・U+1D736〜）、数字と大文字のギリシャ文字は太字の立体。
  - `\mathcal`: 大文字のラテン文字だけ（U+1D49C〜。穴の 8 文字は Letterlike Symbols の文字）。
  - 写像は `symbols.ts` の `inMathAlphabet()`、構文は `math.ts` の `FontStyle` に 4 つのコマンドを足した。`\mathrm` と同じく引数は `{…}` が必須で、中は数式のリスト（空白は無視、`\,` 等の明示の空白と `\textcolor` は書ける）。
- **推測しない（判断）**: 文字体系に形がないものは `component/invalid-math`（error）にし、コマンドごとの hint で書き方を示す。
  - `\mathcal` の小文字・数字・ギリシャ文字、`\mathbf` の小文字のギリシャ文字（hint で `\boldsymbol{\theta}` を勧める）、記号・演算子（`\mathbf{x+y}`。hint で `\mathbf{x}+\mathbf{y}` と外に出すよう示す）、関数名（`\log`、`\operatorname{…}`）、`\text{…}`、`\nabla` `\partial` など。位置はその文字・コマンドの範囲。
  - 直接打ったギリシャ文字で、コマンドのないもの（`Α` U+0391、`ϰ`、`ο`）は、数式のどこでも「未対応の文字」の error にし、hint で使えるコマンドと「ラテン文字に見える大文字と omicron はラテン文字で書く（TeX と同じ）」ことを示す（`\text{…}` は勧めない）。
  - TeX の `\mathbf{a+b}` は `+` を普通に描くが、`\boldsymbol` では太字になる。どちらを採っても片方とずれるので、どちらも中に書けないことにした（外に書けば同じ図になる）。
  - 内側の `\mathrm{…}` や別の文字体系のコマンドは外側を置き換える（TeX の math alphabet と同じ。`\mathbf{x\mathrm{d}}` は 𝐱d）。
- **添字とアクセント（判断: `\mathrm` と同じ扱い）**: 添字は群の後に書く（`\mathbf{W}_q`、`\boldsymbol{\theta}_t`）。群の中の添字（`\mathbf{x_i}`）は TeX と同じく添字も太字になる。アクセントは `\hat{\mathbf{x}}` と `\mathbf{\hat x}` のどちらでも同じ run（𝐱 にアクセント）になる。`\mathrm` がどちらの順でも書けるのに合わせた。
- **抽出される文字列（判断: Unicode の数学用文字）**: SVG の `<text>`・PDF のテキスト・編集可能 PPTX・inspection の `text` は、描いた符号位置（𝐖x、𝜽t、𝒢 = (V,E)）を返す。元の文字（W）に戻すと、太字のベクトル 𝐱 と斜体のスカラー x の区別が検索や読み上げで失われる。数学用文字は読み上げソフトが「mathematical bold capital W」のように読み、NFKC 正規化で元の文字に戻るので検索もできる。描く文字と抽出される文字を同じにする、今までの方針（§6.24。`-` は U+2212 として抽出）とも揃う。
- **幅**: run は `math` フォントの run なので、レイアウトの計測（`measureEm()`）は太字・スクリプトの符号位置そのものの advance を使う（例: W 944 に対し 𝐖 1046、per 1000 units）。描いたラベルの run が重ならず、PDF の各 run の位置と幅が計測と 0.01pt 以内で一致することをテストで確かめた。

## 採らなかった案

- **太字のフォント（STIX Two Text Bold / Bold Italic）を同梱する**: フォントファイル 2 つと slot が増えて配布物が大きくなり、`\mathcal` は別に要る。数式フォントがすべて持っていたので不要。
- **CSS の `font-weight: bold` で合成する**: 測った幅と描いた幅が合わず、出力ごとに合成の太さが変わる。
- **`\mathcal` の小文字を `\mathscr` の形で描く・推測で通常の文字にする**: TeX でも意味のない入力なので error にした。

## 互換性

- これまで error だった入力だけを受け付けるようにした。既存の図の出力は変わらない（例・再現図のハッシュは変えていない。`bun run test` の reproduction-hashes と gallery の検査が通る）。
- TriCL の例を本来の書体に戻すかは、再現図の固定（ハッシュの変更）として別に判断する。

## 限界

- 太字斜体の文字は立体の `math` フォントの run なので、アクセントの位置は傾きを考えない（字形の箱の中央。`math-italic` の文字より 0.05em ほど左になりうる）。
- 太字の記号（`\boldsymbol{\nabla}` など）、`\mathbb`・`\mathscr`・`\mathfrak`、ラベル全体を太字にしたときの数式の太字化は対象外。

## 検証

- `src/core/label/math.test.ts`: 3 つの例の run、各文字体系の写像（穴の 8 文字・ギリシャ文字の異体・数字）、添字・空白・色・内側のコマンド・アクセントの両方の順、誤りの位置と hint、全文字が `math` フォントにあること（cmap）。
- `src/render/label-math.test.ts`: `$\mathbf{W}x$`・`$\boldsymbol{\theta}_t$`・`$\mathcal{G}=(V,E)$`・`$\hat{\mathbf{x}}\bm{1}$` を描き、SVG と inspection の文字列、run の幅が STIX Two Math の advance の和であること、run が重ならないこと、幾何 lint 0 件、PDF の位置・幅・フォントと抽出、component 段階の診断と hint。
- 小さな図を SVG・PDF・PNG に描き、太さ・スクリプトの形・baseline・間隔を目で確かめた。
