JSON Schemaの追加
------------------
ここでは、JSON Schemaを追加して管理画面から料理のレシピを登録する例をご紹介します。また、登録したレシピを画面に表示する方法も合わせてご紹介します。

#### ①雛形ファイルをコピーして新しいSchemaファイルを作成
schemaディレクトリに移動して_SKELETONディレクトリにある_SKELETON.schmea.jsonファイルをコピーし、recipe.schema.jsonファイルを作成します。
```
cd schema
cp _SKELETON/_SKELETON.schema.json recipe.schema.json
```

#### ②管理画面でrecipeを確認
この段階で管理画面左にあるデータメニューにrecipeが表示されます。
recipeメニューをクリックすると、データ一覧がまだ１件もデータが無い状態で表示されます。

データ一覧画面で'New'ボタンをクリックするとレシピの編集画面が表示されます。この段階では雛形のSchemaに定義してあるsome_property1, some_property2という入力項目が表示されています。見出しも'skeleton'になっています。まだ、データは登録しないでください。

#### ③Schemaファイルを編集
雛形からコピーした recipe.schema.jsonをレシピ様に修正します。
* title を変更
* some_property1, some_property2を削除
* categoryを選択式に変更
* 以下の項目を追加 
 
項目名|データ型|内容             |入力チェック
------|-------|----------------|------------
写真  |string | 写真のURLを記入  | 必須
概要  |string | 概要をHTMLで記入 | 必須
材料  |string | 材料をHTMLで記入 | 必須
手順  |string | 手順をHTMLで記入 | 必須

recipe.schema.json
```
{
  "title": "レシピ",            <-- titleを変更
  "type": "object",
  "properties": {
    "id": {...},
    "title": {...},
    "写真": {
      "propertyOrder" : 10,    <-- 表示順
      "type": "string",
      "minLength": 1           <-- 1文字以上入力（必須入力）
    },
    "概要": {
      "propertyOrder" : 11,
      "type": "string",
      "format": "textarea",    <-- 複数行入力する
      "minLength": 1
    },
    "材料": {
      "propertyOrder" : 12,
      "type": "string",
      "format": "html",        <-- HTMLを入力
      "options": {
        "wysiwyg": true        <-- WYSIWYGエディタを使う
      },
      "minLength": 1
    },
    "手順": {
      "propertyOrder" : 13,
      "type": "string",
      "format": "html",
      "options": {
        "wysiwyg": true
      },
      "minLength": 1
    },
    "category": {
      "propertyOrder" : 100,
      "type": "string",
      "enum": ["肉", "魚", "野菜", "たまご", "ご飯", "麺", "パン", "スープ・鍋", "デザート"]
    },
    "tag": {...},
    "status": {...},
    "updated_at": {...},
    "created_at": {...}
  }
}
```
※Chocoでは以下の項目は管理画面で使用している為、必須となります。削除しないでください。  
id, title, category, tag, status, update_at, created_at

変更後に管理画面のレシピ編集画面で確認します。新しく追加した項目が表示されるはずです。
もし、編集画面で全項目が表示されない場合は JSON Schemaの記述ミスがあると思われます。[JSON Schema syntax validation](https://json-schema-validator.herokuapp.com/syntax.jsp)でチェックしてください。

#### ④レシピの画像保存領域を作成
webroot/imgディレクトリに移動して、recipeディレクトリを作成します。recipeディレクトリを作成することで、ブログやページで使用する画像とレシピの画像を分けて管理することができます。
```
cd webroot/img
mkdir recipe
```
この段階で管理画面左にある画像メニューにrecipeが表示されます。
recipeメニューをクリックすると、画像一覧がまだ１件も画像が無い状態で表示されます。この画面でレシピの写真をアップロードすることができます。

#### ⑤管理画面でレシピを入力
ここで、管理画面からレシピを何件か入力します。  
「写真」入力項目には④で作成したレシピの画像保存領域にアップロードした画像ファイルのURLを入力します。

レシピの表示(Routingとテンプレートの追加)
--------------------------------------
ここまでで、レシピを管理画面から登録出来るようになりました。ここからはレシピをサイトのページに表示する方法を説明いたします。

#### ①環境設定を追加
環境設定ファイルでレシピ一覧画面で表示可能な件数を指定可能にします。

config.php
```
/*-------------------------------------------------------------------
 * recipe
 *------------------------------------------------------------------*/
$config['recipe'] = array(
  'limit_per_page' => 5,
);
```

#### ②Routing処理を追加
管理画面から入力したレシピデータをサイトに表示する為に、Routing処理を記述します。
controller/routing.phpに configの初期値設定処理と以下の3つのRouting処理を追加します。

メソッド|URL                     |内容
-------|------------------------|--------------------
GET    | /recipe                | レシピ一覧の表示
GET    | /recipe/:id            | レシピ内容の表示
GET    | /recipe/:filter/:value | categoryやtagで絞ったレシピ一覧の表示

controller/routing.php
```
/*
 * Config初期値設定
 */
if (isset($config['recipe'])) {
  // recipeの環境設定デフォルトを設定
  $default_config_recipe = array(
    'limit_per_page' => 5,
  );
  // config.phpに記述があればデフォルト値を上書き
  $config['recipe'] = array_merge($default_config_recipe, $config['recipe']);
}

/*
 * GETメソッドで /recipe/:filter/:value がリスエストされたら
 * recipe.json ファイルを読み込み、:filterと:valueで抽出して
 * recipe/index.html.twigに表示する
 */
$app->get('/recipe/:filter/:value', function($filter, $value) use ($app, $config) {
  // REQUESTからpageパラメータを取得
  $page = $app->request()->get('page');
  $page = empty($page) ? 1 : $page;

  // JSONデータファイルを読み込み
  $json = new JsonFile(DATA_PATH . '/recipe.json');
  // 新しいデータを上に表示する為、並べ替え
  $json->reverse();

  // JSONデータからページネーションオブジェクトを取得
  // status が'公開'の物でかつ :filterの値が:valueの物を抽出
  // configで指定された件数分、ページを指定して取得
  $pagination = $json->getPagination($page, $config['recipe']['limit_per_page'], function($data) use ($filter, $value){
    return ($data['status'] === '公開' && $data[$filter] === $value) ? true : false;
  });

  // テンプレートに渡すパラメータ配列をセット
  $data = array(
    'pagination' => $pagination,
    'filter' => array(
      'type' => $filter,
      'value' => $value
    )
  );
  // テンプレートを表示
  $app->render('page/recipe/index.html.twig', $data);
})->name('recipe_list_filter');  // SlimのRoute Name機能で'/recipe/:filter/:value'に'recipe_list_filter'と言う名前を割り当て

/*
 * GETメソッドで /recipe/:id がリスエストされたら
 * recipe.json ファイルを読み込み、:idに対応するデータを抽出して
 * recipe/post.html.twigに表示する
 */
$app->get('/recipe/:id', function($id) use ($app) {
  // JSONデータファイルを読み込み
  $json = new JsonFile(DATA_PATH . '/recipe.json');
  // :id に対応するデータを抽出
  $post = $json->find($id);

  // テンプレートに渡すパラメータ配列をセット
  $data = array(
    'post' => $post
  );
  // テンプレートを表示
  $app->render('page/recipe/post.html.twig', $data);
})->name('recipe_post');  // SlimのRoute Name機能で'/recipe/:id'に'recipe_post'と言う名前を割り当て

/*
 * GETメソッドで /recipe がリスエストされたら
 * recipe.json ファイルを読み込み
 * recipe/index.html.twigに表示する
 */
$app->get('/recipe', function() use ($app, $config) {
  // REQUESTからpageパラメータを取得
  $page = $app->request()->get('page');
  $page = empty($page) ? 1 : $page;

  // JSONデータファイルを読み込み
  $json = new JsonFile(DATA_PATH . '/recipe.json');
  // 新しいデータを上に表示する為、並べ替え
  $json->reverse();

  // JSONデータからページネーションオブジェクトを取得
  // status が'公開'の物を抽出
  // configで指定された件数分、ページを指定して取得
  $pagination = $json->getPagination($page, $config['recipe']['limit_per_page'], function($data) {
    return ($data['status'] === '公開') ? true : false;
  });

  // テンプレートに渡すパラメータ配列をセット
  $data = array(
    'pagination' => $pagination
  );
  // テンプレートを表示
  $app->render('page/recipe/index.html.twig', $data);
});
```

#### ③レシピページを作成
Routing処理から呼び出している、レシピ一覧とレシピ内容のページを作成します。
* view/pageディレクトリにrecipeディレクトリを作成
* index.html.twigと post.html.twigを作成

```
view
└── page
    └── recipe
        ├── index.html.twig
        └── post.html.twig
```

index.html.twig
```
{% extends "layout/base.html.twig" %}

{% block page_title %}レシピ{% endblock %}
{% block body_id %}recipe-list{% endblock %}

{#--------------------
 # document header
 #--------------------#}
{% block doc_header %}
  {% embed 'partial/doc_header.html.twig' %}
    {% block content %}
    <h1>レシピ</h1>
      <p class="lead">
        {% if filter %}
          {{filter.type|capitalize}}: {{filter.value}}
        {% else %}
          我が家の健康レシピ
        {% endif %}
      </p>
    {% endblock %}
  {% endembed %}
{% endblock %} {# dec_header #}

{% block layout %}
  {% embed 'layout/8-4.html.twig' %}
    {#--------------------
     # content
     #--------------------#}
    {% block content %}
      {% for post in pagination %}
        <div class="row recipe-row">
          <div class="col-md-4">
            <a href="{{ urlFor('recipe_post', {'id': post.id}) }}">
              <img class="img-responsive img-thumbnail" src="{{post['写真']}}" alt="{{post.title}}">
            </a>
          </div>
          <div class="col-md-8">
            {# title #}
            <h2><a href="{{ urlFor('recipe_post', {'id': post.id}) }}">{{post.title}}</a></h2>

            {# body #}
            <p>{{post['概要']|raw}}</p>

            {# meta info #}
            {% include 'partial/blog/post_meta.html.twig' with {'url_name': 'recipe_list_filter'} %}
          </div>
        </div>
        <hr>
      {% endfor %}

      {% if filter is defined %}
        {% include 'partial/pagination.html.twig' with {
          'pager': pagination.getPaginationData,
          'url': urlFor('recipe_list_filter', {'filter': filter.type, 'value': filter.value})
        } %}
      {% else %}
        {% include 'partial/pagination.html.twig' with {
          'pager': pagination.getPaginationData,
          'url': siteUrl('/recipe')
        } %}
      {% endif %}
    {% endblock %} {# content #}

    {#--------------------
     # sidebar
     #--------------------#}
    {% block sidebar %}
      {% include 'partial/blog/sidebar_post.html.twig' with {
        'data_name': 'recipe',
        'url_name': 'recipe_list_filter'
      } %}
    {% endblock %}
  {% endembed %}
{% endblock %} {# layout #}
```

post.html.twig
```
{% extends "layout/base.html.twig" %}

{% block page_title %}レシピ{% endblock %}
{% block body_id %}recipe-post{% endblock %}

{#--------------------
 # document header
 #--------------------#}
{% block doc_header %}
  {% embed 'partial/doc_header.html.twig' %}
    {% block content %}
    <h1>レシピ</h1>
    <p class="lead">我が家の健康レシピ</p>
    {% endblock %}
  {% endembed %}
{% endblock %} {# dec_header #}

{% block layout %}
  {% embed 'layout/8-4.html.twig' %}
    {#--------------------
     # content
     #--------------------#}
    {% block content %}
      <img class="img-responsive img-thumbnail" src="{{post['写真']}}" alt="{{post.title}}">
      <h2>{{post.title}}</h2>
      <p>{{post['概要']|raw}}</p>

      <h3><span class="glyphicon glyphicon-ok"></span> 材料</h3>
      <p>{{post['材料']|raw}}</p>
      <hr>

      <h3><span class="glyphicon glyphicon-ok"></span> 手順</h3>
      <p>{{post['手順']|raw}}</p>
      <hr>

      {# meta info #}
      {% include 'partial/blog/post_meta.html.twig' with {'url_name': 'recipe_list_filter'} %}
    {% endblock %} {# content #}

    {#--------------------
     # sidebar
     #--------------------#}
    {% block sidebar %}
      {% include 'partial/blog/sidebar_post.html.twig' with {
        'data_name': 'recipe',
        'url_name': 'recipe_list_filter'
      } %}
    {% endblock %}
  {% endembed %}
{% endblock %} {# layout #}
```

#### ④メニューにレシピを作成
サイトのメニューにレシピ一覧へのリンクを作成します。

view/partial/header.html.twig
```
...
<ul class="nav navbar-nav">
  {# Menu Item #}
  ...
  <li class="{{resource_uri starts with '/recipe' ? 'active'}}"><a href="{{siteUrl('recipe')}}">Recipe</a></li>

  {# ----- MENU ITEM SKELETON -----
  <li class="{{resource_uri == '__PATH__' ? 'active'}}"><a href="{{siteUrl('__PATH__')}}">__MENU_TITLE__</a></li>
   -------------------------------- #}
</ul>
...
```

#### ⑤動作確認
メニューからレシピ一覧を表示して動作確認を行います。レシピ内容の表示やサイドバーからカテゴリやタグで絞ったレシピ一覧も表示できます。

今回のサンプルでよく分からなかった所は [Slim Framework](http://www.slimframework.com/)や[Twigテンプレート](http://twig.sensiolabs.org/)、[Bootstrap](http://getbootstrap.com/)、[JSON Editor](https://github.com/jdorn/json-editor)のサイトで確認してみてください。