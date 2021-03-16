# shortcodes

## 自作shortcodes

### collapsable

パス：`layouts\shortcodes\collapsable.html`

[使い方](https://blog.opuappnavi.com/post/how-to-write-an-article/#%E6%8A%98%E3%82%8A%E3%81%9F%E3%81%9F%E3%81%BF)

### comment

パス：`layouts\shortcodes\comment.html`

`{{<comment>}}`と`{{</comment>}}`で囲った部分は描画されなくなる。Hugoのコメント(`{{/*`＆`*/}}`)とほぼ同じだが、シンタックスハイライトが効く（＝全部緑にならない）点が異なる。

### safe-html

パス：`layouts\shortcodes\safe-html.html`

markdownファイル内でhtmlをそのまま埋め込みたいとき、`{{<safe-html>}}`と`{{</safe-html>}}`で囲むと上手くいく。

### slide-frame

パス：`layouts\shortcodes\slide-frame.html`

スライドを埋め込める。実際の動作は、[ここ](https://blog.opuappnavi.com/post/how-to-write-an-article/#%E3%82%B9%E3%83%A9%E3%82%A4%E3%83%89)を参照。

### unity

パス：`layouts\shortcodes\unity.html`

[使い方](https://blog.opuappnavi.com/post/how-to-write-an-article/#unity-webgl%E3%81%AE%E5%9F%8B%E3%82%81%E8%BE%BC%E3%81%BF)
