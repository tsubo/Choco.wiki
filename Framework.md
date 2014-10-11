[Slim Framework](http://www.slimframework.com/)の機能を使用すると、URLとPHPの処理を関連付け、PHPで処理した結果をTwigテンプレートで表示することが出来ます。

ここでは簡単な「おみくじ」ページを作成して Slim Frameworkの使い方をご紹介します。

#### Routing
controller/routing.phpに URLとPHPの処理を記述します。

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

