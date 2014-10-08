テンプレート
-----------

TODO: ここにTwigを使ったレイアウト指定の概要を記述

レイアウトファイル
-----------------
レイアウト関連のテンプレートは view/layout ディレクトリに格納されています。
```
view/layout
├── base.html.twig    基本レイアウト
├── 12.html.twig      コンテンツレイアウト（サイドバー無し）
├── 3-9.html.twig     コンテンツレイアウト（3:9比率の左サイドバー）
├── 4-8.html.twig     コンテンツレイアウト（4:8比率の左サイドバー）
├── 8-4.html.twig     コンテンツレイアウト（8:4の比率の右サイドバー）
└── 9-3.html.twig     コンテンツレイアウト（9:3の比率の右サイドバー）
```

### 基本レイアウト（base.html.twig）
- Chocoの各ページは base.html.twigを継承して、差分のみを記述します。
- base.html.twigは上から順に以下のブロックで構成されています。
```Twig:base.html.twig
<!DOCTYPE html>
<html lang="jp">
<head>...</head>
<body>
  {% block header %}
    {% include 'partial/header.html.twig' %}
  {% endblock %}
  
  {% block doc_header %}
  {% endblock %}

  {% block layout %}
  {% endblock %}

  {% block footer %}
    {% include 'partial/footer.html.twig' %}
  {% endblock %}
</body>
</html>
```

ブロック    | 内容
-----------|------
header     | メニューを表示
doc_header | ページタイトル、説明文を表示
layout     | コンテンツレイアウトを指定し<br>ページ内容とサイドバーを表示
footer     | ページフッタを表示

### コンテンツレイアウト

TODO: ここにコンテンツレイアウトの説明を記述

TODO: ここにコンテンツレイアウトの指定方法を記述

共通部品
---------
ヘッダやフッタ、サイドバー等の共通部品テンプレートは view/parthial ディレクトリに格納されています。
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