要求事項
-------
- PHP 5.4+ が使えること
- Apacheで mod_rewriteが使えること。もしくは同等の機能が使えること。

インストール
-----------
### 手動インストール
Choco の[最新版をダウンロード](https://github.com/tsubo/Choco/zipball/master)して解凍

### git clone でインストール
```
git clone https://github.com/tsubo/Choco.git
```

### composer でライブラリをインストール
```
cd your_choco_dir
curl -s https://getcomposer.org/installer | php
php composer.phar install
```

動作確認
-------
**webroot**ディレクトリに移動し、PHPビルトインサーバでChocoを起動
```
cd your_choco_dir/webroot
php -S localhost:8000
```
wwwブラウザで http://localhost:8000 を表示

ブログ
-----
ブログ記事の編集は管理画面から行います。  
ログインすると管理画面が使えるようになります。  
User/Passwordは config.php内で指定します。

ページの作成
-----------
ページを作成するには view/pageディレクトリに .html.twigファイルを作成します。

#### ①view/pageディレクトリに移動
#### ②雛形ファイルをコピーして新しいページを作成
- **_SKELETON.html.twig**（雛形ファイル）をコピーしてファイル名を変更。
  この説明では new_page.html.twigとします。
- http://localhost:8000/new_page で新しいページが表示されることを確認。

#### ③ページ情報を変更
- テキストエディタを使ってnew_page.html.twigの内容を変更します。
- 変更後にhttp://localhost:8000/new_page でページ情報が変更されていることを確認。

```
{#--------------------
 # page title
 #--------------------#}
{% block page_title %}__PAGE TITLE__{% endblock %}

{#-----------------------------------------------------
 # body id (This is used to identify the page by css.)
 #-----------------------------------------------------#}
{% block body_id %}__BODY ID__{% endblock %}

{#--------------------
 # document header
 #--------------------#}
{% block doc_header %}
  {% embed 'partial/doc_header.html.twig' %}
    {% block content %}
      <h1>__DOC HEADER TITLE__</h1>
      <p class="lead">__DOC HEADER LEAD__</p>
    {% endblock %}
  {% endembed %}
{% endblock %} {# dec_header #}
```
変更箇所            | 内容
-------------------|-----
\_\_PAGE_TITLE\_\_ | HTMLの titleタグ
\_\_BODY_ID\_\_    | HTMLの bodyタグの id属性。<br>ページ固有のIDを任意に指定。<br>cssでページ固有の設定をする為に使用します。<br>必要が無ければ設定しなくても大丈夫です。
\_\_DOC HEADER TITLE\_\_ | ページ上部に表示されるタイトル
\_\_DOC HEADER LEAD\_\_  | ページ上部に表示される、ページの説明文

#### ④ページ内容を変更
テキストエディタを使ってnew_page.html.twigの内容を変更します。  
**\_\_CONTENT\_\_**の部分にHTMLでページ内容を記述します。

```
{% block layout %}
  {% embed 'layout/12.html.twig' %}
    {#--------------------
     # content
     #--------------------#}
    {% block content %}
      __CONTENT__  <--- この部分にHTMLでページ内容を記述します。
    {% endblock %} {# content #}
  {% endembed %}
{% endblock %} {# layout #}
```

[Markdown形式](http://ja.wikipedia.org/wiki/Markdown)でページ内容を記述することも出来ます。
```
{% block layout %}
  {% embed 'layout/12.html.twig' %}
    {#--------------------
     # content
     #--------------------#}
    {% block content %}
      {% markdown %}        <--- markdown ブロックで囲む。
        # Mark Down の例
        ## ヘッダ2          <--- ここにmarkdownでページ内容を記述します。
        ### ヘッダ3

        * リスト1
        * リスト2
        * リスト3
      {% endmarkdown %}     <--- markdown ブロックで囲む。
    {% endblock %} {# content #}
  {% endembed %}
{% endblock %} {# layout #}
```

ページファイルの場所とURLの関係
-----------------------------

ページファイルの場所                  | URL
------------------------------------|------------------
view/page/index.html.twig           | /
view/page/sub.html.twig             | /sub
view/page/sub/index.html.twig       | /sub (上と同じ)
view/page/sub/page.html.twig        | /sub/page
view/page/a/very/long/url.html.twig | /a/very/long/url

メニューの追加
-------------
新しく作成したページをメニューに追加するには、テキストエディタで view/partial/header.html.twigファイルを編集します。
#### ①view/partialディレクトリに移動
#### ②peader.html.twig を編集
MENU ITEM SKELETON と書かれた部分の li タグをコピーして  
li タグを１行増やします。
```
<ul class="nav navbar-nav">
  {# Menu Item #}
  <li class="{{resource_uri == '/' ? 'active'}}"><a href="{{siteUrl('/')}}">Home</a></li>
  <li class="{{resource_uri == '/page' ? 'active'}}"><a href="{{siteUrl('page')}}">Page</a></li>
  <li class="{{resource_uri starts with '/blog' ? 'active'}}"><a href="{{siteUrl('blog')}}">Blog</a></li>
  <li class="{{resource_uri == '/contact' ? 'active'}}"><a href="{{siteUrl('contact')}}">Contact</a></li>

  <li class="{{resource_uri == '__PATH__' ? 'active'}}"><a href="{{siteUrl('__PATH__')}}">__MENU_TITLE__</a></li>

  {# ----- MENU ITEM SKELETON -----  *** ↓ ここをコピーして ↑ 上に１行 li タグを増やす ***
  <li class="{{resource_uri == '__PATH__' ? 'active'}}"><a href="{{siteUrl('__PATH__')}}">__MENU_TITLE__</a></li>
   -------------------------------- #}
</ul>
```

\_\_PATH\_\_と\_\_MENU_TITLE\_\_を変更する。  
\_\_PATH\_\_は２箇所あります。'/'の有無に注意して下さい。
以下の例ではnew_page.html.twigが追加されたと想定。  
```
<li class="{{resource_uri == '/new_page' ? 'active'}}"><a href="{{siteUrl('new_page')}}">新しいページ</a></li>
```

http://localhost:8000 で新しいメニューが表示されることを確認。


