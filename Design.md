Chocoはフロントエンドのフレームワーク（HTML,CSS,JS）に [Bootstrap](http://getbootstrap.com/) を使用しています。Bootstrapをベースとして、ご自身のCSSを追記することでデザインを変更します。

Bootstrapは統一感のある様々なパーツがあります。詳細は [Bootstrap](http://getbootstrap.com/)のドキュメントをご参照ください。

#### CSSファイル
Choco固有のCSSは webroot/assets/css/base.css ファイルに記述します。
```
webroot
└── assets
    └── css
        └── base.css
```

#### CSS変更例
デフォルトでは紫色のドキュメントヘッダの色を変更してみます。

base.css
```
/*
 * doc header
 */
.choco-doc-header {
/* background-color: #6f5499; */
  background-color: #44210a;
  ...
}
...
.choco-doc-header p {
/* color: #cdbfe3; */
  color: #bb5d1a;
  ...
}
```
