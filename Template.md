テンプレート
-----------

レイアウト
---------
```
view/layout
├── 12.html.twig      コンテンツ部分のレイアウト（カラム構成無し）
├── 3-9.html.twig     コンテンツ部分のレイアウト（3:9のカラム構成）
├── 4-8.html.twig     コンテンツ部分のレイアウト（4:8のカラム構成）
├── 8-4.html.twig     コンテンツ部分のレイアウト（8:4のカラム構成）
├── 9-3.html.twig     コンテンツ部分のレイアウト（9:3のカラム構成）
└── base.html.twig    ページの基本レイアウト
```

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
