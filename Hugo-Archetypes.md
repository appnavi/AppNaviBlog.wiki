# archetypes

## authors

- パス：`archetypes\authors\_index.md`
  - 項目のコメントアウト
    - role
    - organizations
    - education
    - social
    - email
    - user_groups
  - 項目の追加
    - university
      - facluty：学域
      - department：学類
      - course：課程
      - enrollment：入学した年度(西暦の数値 例：「2019」)
      - year_offset: 留年・飛び級などで学年がずれる場合、そのずれた年数(例：「1」「-1」) (空白のままなら無視される)
      - grade_label: 「〇年」「M〇」の代わりに別の文言を表示したい場合 (空白のままなら無視される)
- パス：`archetypes\authors\avatar.jpg`
  - [Fork元](https://github.com/wowchemy/starter-academic/blob/master/exampleSite/content/authors/admin/avatar.jpg)から引用

## post

- パス：`archetypes\post\index.md`
  - 項目の削除
    - lastmod：設定`enableGitInfo`により、最終更新が自動で設定される。
