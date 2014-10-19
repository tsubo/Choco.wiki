テンプレート
-----------
Chocoでは[Twig](http://twig.sensiolabs.org/)テンプレートを使って、ページのレイアウトを構成しています。
ここではレイアウト理解する上で必要な、Twigの機能をご紹介します。

#### extends（テンプレートの継承）
extendsで他のテンプレートを継承して、差分のみ記述することが出来ます。

親テンプレート(parent.html.twig)
```
<!DOCTYPE html>
<html>
  <head>...</head>
  <body>
    <div id="content">
      {% block content %}
        ここは子テンプレートで上書きできます。
      {% endblock %}
    </div>
  </body>
</html>
```

子テンプレート(child.html.twig)
```
{% extends "parent.html" %}
{% block content %}
  <h1>継承の例</h1>
  <p>
    親テンプレートのcontentブロックを
    子テンプレートで上書きします。
  </p>
{% endblock %}
```

#### include（テンプレートの埋め込み）
include文で他のテンプレートを埋め込むことができます。
```
{% include 'footer.html.twig' %}
```

#### embed（継承と埋め込み）
embedはincludeとextendsの機能を合わせた物です。
includeのように他のテンプレートを埋め込むことができて、
extendsのようにincludeしたテンプレート内のblockを上書きすることもできます。

```
{% embed "footer.html.twig" %}
  {% block copylight %}
    <p>&copy; 2014 foo bar</p>
  {% endblock %}
{% endembed %}
```

#### その他の機能

Twigには上記以外にも様々な便利な機能があります。  
詳細は [Twigのドキュメント](http://twig.sensiolabs.org/documentation)をご参照ください。

レイアウトファイル
-----------------
Chocoのレイアウト関連のテンプレートは view/layout ディレクトリに格納されています。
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
base.html.twigは上から順に以下のブロックで構成されています。
```Twig:base.html.twig
<!DOCTYPE html>
<html lang="jp">
<head>...</head>
<body>
  {% block header %}
    {% include 'partial/header.html.twig' %}  {# header共通部品を組込み #}
  {% endblock %}
  
  {% block doc_header %}
    {# 未定義 #}
  {% endblock %}

  {% block layout %}
    {# 未定義 #}
  {% endblock %}

  {% block footer %}
    {% include 'partial/footer.html.twig' %}  {# footer共通部品を組込み #}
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
base.html.twigの layoutブロックではコンテンツレイアウトを差し替えることで、サイドバーの有無と左右の位置、横幅を指定することが出来ます。横幅の単位は全体を12列と考え、何列分の幅を使うかという指定になります。

##### コンテンツレイアウトの種類
テンプレート   | 左サイドバー | コンテンツ | 右サイドバー
--------------|-------------|-----------|----------
12.html.twig  | 無し        | 12列      | 無し
3-9.html.twig | 3列         | 9列       | 無し
4-8.html.twig | 4列         | 8列       | 無し
8-3.html.twig | 無し        | 8列       | 3列
8-4.html.twig | 無し        | 8列       | 4列

##### コンテンツレイアウトの指定方法
view/page/new_page.html.twig
```
{% extends "layout/base.html.twig" %}           {# 基本レイアウトを継承 #}
...
{% block layout %}                              {# layoutブロックを記述 #}
  {% embed 'layout/8-3.html.twig' %}            {# コンテンツレイアウトを3列の右サイドバーに指定 #}
    {% block content %}                         {# コンテンツレイアウトのcontentブロックを記述 #}
      <h1>コンテンツ<h1>
      <p>ここにHTMLでコンテンツを記述します</p>
    {% endblock %}

    {% block sidebar %}                         {# コンテンツレイアウトのsidebarブロックを記述 #}
　　　　<ul>
         <li>サブメニューとか</li>
         <li>バナー広告とか</li>
       </ul>
    {% endblock %}
  {% endembed %}
{% endblock %}
```

共通部品
---------
ヘッダやフッタ、サイドバー等の共通部品テンプレートは view/parthial ディレクトリに格納されています。
```
view/partial/
├── admin                                   # 管理画面関連のテンプレートを格納
│   ├── doc_header_admin_image.html.twig    # 画像管理関連のドキュメントヘッダ
│   ├── doc_header_admin_json.html.twig     # jsonデータ（ブログ）関連のドキュメントヘッダ
│   ├── panel_list_group1.html.twig         # メニューで使用するパネルリスト
│   ├── panel_list_group2.html.twig         # サブメニューで使用するパネルリスト
│   ├── sidebar_admin.html.twig             # メニュー
│   └── sidebar_admin_json.html.twig        # jsonデータ（ブログ）用サブメニュー
│
├── blog                                    # ブログ関連のテンプレートを格納
│   ├── post_calendar.html.twig             # ブログのカレンダ
│   ├── post_meta.html.twig                 # ブログのメタデータ
│   └── sidebar_blog.html.twig              # ブログのサイドバー
│
├── doc_header.html.twig                    # ドキュメントヘッダ
├── flash.html.twig                         # エラーメッセージの表示
├── footer.html.twig                        # フッタ
├── header.html.twig                        # ヘッダ（メニュー）
└── pagination.html.twig                    # ブログ等のページネーション
```

ページ作成
---------
Chocoの各ページは base.html.twigを継承して、差分のみを記述します。
  
view/page/new_page.html.twig
```
{% extends "layout/base.html.twig" %}           {# 基本レイアウトを継承 #}

{% block doc_header %}                          {# doc_heaerブロックを記述 #}
  {% embed 'partial/doc_header.html.twig' %}	{# doc_header共通部品を埋め込み #}
    {% block content %}                         {# doc_headerのcontentブロックを記述 #}
      <h1>ページタイトル</h1>
      <p class="lead">ページの説明文</p>
    {% endblock %}
  {% endembed %}
{% endblock %}

{% block layout %}                              {# layoutブロックを記述 #}
  {% embed 'layout/8-3.html.twig' %}            {# コンテンツレイアウトを埋め込み #}
    {% block content %}                         {# コンテンツレイアウトのcontentブロックを記述 #}
      コンテンツ内容 
    {% endblock %}

    {% block sidebar %}                         {# コンテンツレイアウトのsidebarブロックを記述 #}
      サイドバー内容
    {% endblock %}
  {% endembed %}
{% endblock %}
```

MarkDown
--------
[Markdown形式](http://ja.wikipedia.org/wiki/Markdown)でページ内容を記述することも出来ます。
```
{% block layout %}
  {% embed 'layout/12.html.twig' %}
    {% block content %}
      {% markdown %}        <--- markdown ブロックで囲む。
        # Mark Down の例    <--- ここにmarkdownでページ内容を記述します。
        ## ヘッダ2
        ### ヘッダ3

        * リスト1
        * リスト2
        * リスト3
      {% endmarkdown %}     <--- markdown ブロックで囲む。
    {% endblock %}
  {% endembed %}
{% endblock %}
```