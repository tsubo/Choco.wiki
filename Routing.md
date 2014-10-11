[Slim Framework](http://www.slimframework.com/)のRouting機能を使用すると、URLとPHPの処理を関連付け、PHPで処理した結果をTwigテンプレートで表示することが出来ます。

ここでは簡単な「おみくじ」ページを作成して Slim Frameworkの使い方をご紹介します。

#### ①ルーティング
Chocoでは controller/routing.phpに ユーザが定義する URLとPHPの処理を記述します。

contoller/routing.php
```
/*
 * GETメソッドで /omikuji がリスエストされたら
 * ランダムにおみくじの結果を決めて
 * omikuji.html.twigを表示する
 */
$app->get('/omikuji', function () use ($app){
  // おみくじの結果
  $omikuji = array('大吉', '中吉', '小吉', '吉', '末吉', '凶', '大凶');
  // おみくじ結果に対応する色
  $colors = array('success', 'success', 'info', 'info', 'warning', 'warning', 'danger');
  // ランダムにおみくじの結果を決める
  $index = array_rand($omikuji);

  // テンプレートに渡すパラメータ配列をセット
  $data = array(
    'result' => $omikuji[$index],
    'color' => $colors[$index]
  );
  // テンプレートを表示
  $app->render('page/omikuji.html.twig', $data);
});
```

#### ②テンプレートでパラメータ変数を展開
page/omikuji.html.twig
```
{% extends "layout/base.html.twig" %}
{% block page_title %}おみくじ{% endblock %}
{% block body_id %}omikuji{% endblock %}

{% block doc_header %}
  {% embed 'partial/doc_header.html.twig' %}
    {% block content %}
      <h1>おみくじ</h1>
      <p class="lead">あなたの今日の運勢は？</p>
    {% endblock %}
  {% endembed %}
{% endblock %}

{% block layout %}
  {% embed 'layout/12.html.twig' %}
    {% block content %}
      <div class="alert alert-{{ color }}">  <-- 'color'パラメータを展開（BootstrapのCSSで色を指定）
        <h2>{{ result }}です</h2>            <-- 'result'パラメータを展開（おみくじの結果を表示）
      </div>
    {% endblock %}
  {% endembed %}
{% endblock %}
```

#### ③動作確認
http://localhost:8000/omikuji を表示して動作確認。  
リロードする度におみくじの結果が変るはずです。

#### ④デバッグ
もし、期待する結果が表示されなかった場合はどこかに記述ミスがあるはずです。設定ファイルでデバッグモードをtrueにして実行してみてください。エラー箇所の情報が表示されますので、それを見てエラー箇所を修正します。

config.php
```
/*-----------------------------------------------------------------------------
 * Slim Framework
 *----------------------------------------------------------------------------*/
$config['slim'] = array(
	'debug' => true,
	'log.enabled' => true,
);	

/*-----------------------------------------------------------------------------
 * Twig Template
 *----------------------------------------------------------------------------*/
$config['twig'] = array(
	'debug' => true,
);	
```