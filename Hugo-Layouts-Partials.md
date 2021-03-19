# partials

## 関数

partialsの最後の行に`{{ return 戻り値 }}`と書くことで、戻り値を持った関数のように扱える。
`layouts/partials/functions`内にまとめている。

### 自作関数

#### university_current_year

- パス：`layouts\partials\functions\university_current_year.html`
- 引数：なし
- 戻り値：現在の年度（数値）

#### university_grade

- パス：`layouts\partials\functions\university_grade.html`
- 引数：著者の大学情報
- 戻り値：著者の学年（文字列）
- 使用方法
  1. `{{ $page := (著者のページ) }}`
  2. `{{ $year : = partial "functions/university_grade" $page.Params.University }}`

## Widget

Wowchemy独自仕様。通常Hugoでは一つのmarkdownファイルにつき一つのページが作成されるが、`index.md`のフロントマッターで`type = "widget_page"`(yaml形式)と指定すれば、`index.md`と同階層のmarkdownのファイル全てが縦にならんだ1つのページが出力される。このサイトではホームと`about`ページでWidgetを使用している。

詳しくは[公式ドキュメント](https://wowchemy.com/docs/getting-started/page-builder/)参照。

### 自作Widget

#### fields

パス：`layouts\partials\widgets\fields.html`

アプリNavi部員が触ったことある分野をアイコン＆テキストで一覧にしたもの。

`assets/media/icon-pack`下にあるアイコンは自作。
ARアイコンは[ここ](https://www.flaticon.com/free-icon/augmented-reality_2277283?term=augmented%20reality&page=1&position=58&page=1&position=58&related_id=2277283&origin=tag)から引用。
それ以外は[Font Awesome](https://fontawesome.com/)のアイコン。

#### members

パス：`layouts\partials\widgets\members.html`

部員人数の円グラフ2種類（学年別と学類別）。グラフの描画には[Google Charts](https://developers.google.com/chart)を使用している。

Wiki作成時点でのWowchemyの最新版では[Plotly](https://plotly.com/)によるグラフ描画shortcodeが実装された。しかしながらPlotlyのスクリプトが読み込まれないという問題があるため、引き続きGoogle Chartsを使用している。
