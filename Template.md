テンプレート
-----------

レイアウトファイル
-----------------
```
view/layout
├── 12.html.twig      コンテンツレイアウト（カラム構成無し）
├── 3-9.html.twig     コンテンツレイアウト（3:9のカラム構成）
├── 4-8.html.twig     コンテンツレイアウト（4:8のカラム構成）
├── 8-4.html.twig     コンテンツレイアウト（8:4のカラム構成）
├── 9-3.html.twig     コンテンツレイアウト（9:3のカラム構成）
└── base.html.twig    基本レイアウト
```

### 基本レイアウト（base.html.twig）

<table>
  <tr>
    <td>head（HTMLのheadタグ部分。CSSの指定等）</td>
  </tr>
  <tr>
    <td>header（メニューを表示）</td>
  </tr>
  <tr>
    <td>document header（ページタイトル、説明文を表示）</td>
  </tr>
  <tr>
    <td>content（レイアウト指定とページ内容の表示）</td>
  </tr>
  <tr>
    <td>footer（ページフッタを表示）</td>
  </tr>
  <tr>
    <td>javascript（javascriptの指定）</td>
  </tr>
</table>

### コンテンツレイアウト

共通部品
---------
```
view/partial/
├── admin
│   ├── doc_header_admin_image.html.twig
│   ├── doc_header_admin_json.html.twig
│   ├── panel_list_group1.html.twig
│   ├── panel_list_group2.html.twig
│   ├── sidebar_admin.html.twig
│   └── sidebar_admin_json.html.twig
├── blog
│   ├── post_meta.html.twig
│   └── sidebar_blog.html.twig
├── doc_header.html.twig
├── flash.html.twig
├── footer.html.twig
├── header.html.twig
└── pagination.html.twig
```
