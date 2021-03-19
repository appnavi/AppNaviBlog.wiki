# assets

- パス：`assets\jsconfig.json`
  - バージョン管理対象外のファイル
  - 消しても自動で再生成されるので、無視していい。

## js

- パス：`assets\js\custom.js`
  - このファイルが不要になったときは、`config/_default/params.yaml`の項目`plugin_js`から`custom`を削除すること
  - カードリンクで背景をクリックしたときもページに遷移する機能を実装

## media

- パス：`assets\media\hero.jpg`
  - hero画像
  - ホームで使用している
- パス：`assets\media\icon.png`
  - サイトのアイコン
  - [アプリNaviホームページ](https://opuappnavi.com/#/)のアイコンを流用

### icon-pack

アイコンとして使うsvg画像。`augmented-reality.svg`以外は自作。現状aboutページでのみ使用している。

## scss

- パス：`custom.scss`
  - カスタムスタイル
