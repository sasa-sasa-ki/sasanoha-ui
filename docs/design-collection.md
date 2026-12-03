# デザイン集合（Design Collection）— sasanoha-design

コンポーネントにスタイルを書かず、外観を別の SCSS にまとめて差し替えるための最初の試作です。題材は sasanoha-voice の声質調整画面で、美術室の `templates/sasanoha-design/` と同じ値を使います。

- **状態**: 試作。API 名・セレクタ名・パッケージの出口は未確定（`projects/sasanoha-ui/project.md` の方針どおり）。
- **作成日**: 2026-12-04
- **前提**: 動作（状態の切り替え・ドラッグ・キーボード操作）は Core と Vue/React Adapter が受け持つ。この SCSS は見た目だけを受け持ち、動作を変えない。

## ファイル

| ファイル | 役割 |
| --- | --- |
| `styles/tokens/_sasanoha-design.scss` | 値の正。Sass map に一つだけ置き、`custom-properties` mixin で `--sh-*` に書き出す |
| `styles/parts/_*.scss` | 部品ごとの見た目。各ファイルは `styles` mixin を一つだけ持ち、値は必ず `var(--sh-*)` で参照する |
| `styles/collections/sasanoha-design.scss` | デザイン集合。値と使う部品をテーマのルート属性の内側にまとめて展開する |

部品: `base`（土台）、`icon-button`、`tooltip`、`tabs`、`tree`（エクスプローラーの行）、`segmented`（聴き比べの切り替え）、`knob`（つまみ）、`graph`（比較グラフ）、`xy-pad`（声質マップ）。

## 使い方

### 1. CSS にする

```sh
npx sass --no-source-map styles/collections/sasanoha-design.scss dist/sasanoha-design.css
```

Astro では、SCSS をそのまま読み込めば Astro の Sass 処理に任せられます。独自のビルドは足しません。

### 2. テーマのルートに属性を付ける

```html
<div data-sasanoha-theme="sasanoha-design">
  …ここから内側に効く…
</div>
```

出力される規則は、すべて `[data-sasanoha-theme=sasanoha-design]` の内側に限られます。ページの他の部分には効きません。テーマを実行時に切り替えたいときは、この属性の値を書き換えます（別のデザイン集合の CSS も読み込んでおく）。

### 3. 部品に `data-part` を付ける

コンポーネント側は class ではなく、安定した `data-part`（部品名）と状態の属性を出すだけにします。見た目のための class は要りません。

```html
<div data-part="knob" data-state="out-of-range">
  <div data-part="knob-dial" data-tip="±3 半音までが録音素材の安全域">
    <svg width="52" height="52" viewBox="0 0 52 52" aria-hidden="true">
      <path data-part="knob-track" d="…"></path>
      <path data-part="knob-range" d="…"></path>
      <circle data-part="knob-cap" cx="26" cy="26" r="15"></circle>
      <path data-part="knob-needle" d="…"></path>
    </svg>
    <input data-part="knob-input" type="range" aria-label="ピッチ">
  </div>
  <span data-part="knob-value">+4.5 半音</span>
  <span data-part="knob-label">ピッチ</span>
</div>
```

## DOM 契約

各部品の SCSS の先頭にも同じ内容を書いています。

| 部品 | `data-part` | 状態の属性 |
| --- | --- | --- |
| アイコンボタン | `icon-button` | `aria-pressed="true"` |
| 短い説明 | 任意の要素に `data-tip="…"` | 向き `data-tip-side="right \| left"` |
| タブ | `tab-list` > `tab`、`tab-mark`、`tab-panel` | `aria-selected="true"` |
| エクスプローラー | `tree` > `tree-item`、`tree-mark` | `aria-current="true"`、種類 `data-kind="folder \| wav \| json \| vois"`、深さ `style="--depth: 1"` |
| 切り替え | `segmented` > `segmented-item` | `aria-pressed="true"` |
| つまみ | `knob` > `knob-dial`（`knob-track`・`knob-range`・`knob-cap`・`knob-needle`・`knob-input`）、`knob-value`、`knob-label` | `data-state="default \| changed \| out-of-range"` |
| 比較グラフ | `graph` > `graph-line`・`graph-area`・`graph-label` | 線の種類 `data-variant="after \| reference \| voice \| grid \| mark"`、聴き比べ中 `data-compare="reference"` |
| 声質マップ | `xy-pad` > `xy-axis`・`xy-ref`・`xy-thumb` | 点の位置は `left` / `top` を % で与える |

状態は、使えるところでは ARIA 属性（`aria-pressed` など）をそのまま使います。読み上げのための属性と見た目の条件を一つにして、二重管理を避けるためです。ARIA に無い状態だけ `data-state` を使います。

## CSS の仕組み（詳しめの説明）

### 値は CSS カスタムプロパティで渡す

`custom-properties` mixin は、Sass map の各項目を `--sh-名前: 値;` に変えて、テーマのルートに書き出します。部品の SCSS は `var(--sh-accent)` のように参照するだけなので、

- 色を替えるときは部品の SCSS に触れず、map か上書き（下記）だけを変えればよい
- カスタムプロパティは子要素に受け継がれるので、ルートに一度書けば内側のすべての部品に届く

という形になります。Sass の変数（`$accent`）はビルド時に値へ置き換わって消えますが、カスタムプロパティは実行時にも残るので、ブラウザの開発ツールで値を確かめたり、属性を書き換えて切り替えたりできます。

### 製品の色に替える

```scss
@use '../tokens/sasanoha-design' as tokens;

[data-sasanoha-theme='my-product'] {
  @include tokens.custom-properties(('accent': #e07aa8, 'accent-bg': #4a2638));
  // 以下は sasanoha-design.scss と同じ @include を並べる
}
```

引数の map が元の値より優先されます（`map.merge` の後勝ち）。

### 部品の mixin が出す規則の形

各部品の `styles` mixin は、`[data-part='knob'] { … }` のような規則を、呼び出した場所の内側に書き出します。デザイン集合ではテーマのルートの中で呼ぶので、コンパイル結果は

```css
[data-sasanoha-theme=sasanoha-design] [data-part=knob-range] { stroke: var(--sh-accent); }
```

のように「テーマのルートの子孫にある部品」だけに効く規則になります。

### つまみの見た目と操作の分担

- 円・弧・指針は SVG で描きます。`knob-range`（値の弧）の `d` 属性と `knob-needle` の座標は、値から角度（−135°〜+135°）を計算して動作側が与えます。SCSS は線の色・太さ・端の丸め（`stroke-linecap: round`）だけを決めます。
- 弧の色は `stroke` で塗ります。SVG の線は `color` ではなく `stroke` で色が決まるので、`stroke: var(--sh-accent)` と書きます。
- キーボードと読み上げのために、本物の `<input type="range">`（`knob-input`）を円の中に置き、画面からは隠します。`display: none` にすると Tab で選べなくなるので、1px に縮めて `clip` で切り抜く「見た目だけ隠す」方法を使います。
- 隠した入力にフォーカスが来ても枠は見えません。そこで `knob-dial:has([data-part=knob-input]:focus-visible)` と書き、「中の入力にキーボードのフォーカスがある円」に枠を出します。`:has()` は「中にこれを含む要素」を選ぶセレクタです。
- `touch-action: none` は、タッチで縦にドラッグしたときに画面がスクロールしないようにする指定です。

### 比較グラフの線

- グラフは横に伸び縮みさせるため、SVG に `preserveAspectRatio="none"` を付けます。このままだと線も引き伸ばされて太さが変わるので、`vector-effect: non-scaling-stroke` で線の太さを画面上の px のまま保ちます。
- 「元の声」は破線（`stroke-dasharray: 5 4` ＝ 5 描いて 4 空ける）にして、色だけでなく形でも区別します。

### 声質マップの点

- `translate: -50% -50%` は、点の中心を `left` / `top` の位置に合わせる指定です（点の左上ではなく中心がその位置に来る）。
- 憲章で影は使わないため、点の縁取りは `box-shadow: 0 0 0 1px`（ぼかし 0・広がり 1px の輪）で描いています。影ではなく線として使っています。

### ボタンの既定の見た目を外す

`base` は `:where(button[data-part])` で、部品になったボタンだけブラウザ既定の枠や背景を外します。`:where()` の中のセレクタは詳細度が 0 になるので、利用側が後から書いた規則で簡単に上書きできます。

## 未決事項

- `data-part` の名前と、ARIA 属性との分担。Tabs の最小試作で Vue と React の両方から同じ属性を出せるかを確かめる。
- `@layer` を使って、デザイン集合と利用側の規則の優先順位を決めるか。
- 値の正を、この Sass map と `sasanoha.ui.config.ts` のどちらに置くか（両方に書かない）。
- 配布の形（生成済みの CSS と SCSS ソースの両方を出すか）とパッケージ名。
- 白い版（ライトテーマ）。
