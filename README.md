# sasanoha-ui
創作者向けのAstro・Vue・React対応UIライブラリ。Headless動作と自由なデザインを両立する。

## デザイン集合（試作）

コンポーネントにスタイルを書かず、外観を SCSS のデザイン集合として差し替える方式の最初の試作です。

| 場所 | 内容 |
| --- | --- |
| `styles/collections/sasanoha-design.scss` | デザイン集合 sasanoha-design（濃色＋水色の作業画面） |
| `styles/tokens/` | 値（CSS カスタムプロパティ `--sh-*` に書き出す） |
| `styles/parts/` | 部品ごとの見た目（`data-part` を入口にする mixin） |
| [docs/design-collection.md](docs/design-collection.md) | 使い方、DOM 契約、CSS の仕組み、未決事項 |
