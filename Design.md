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

#### （例）ドキュメントヘッダの背景色を変更
デフォルトでは紫色のドキュメントヘッダの色をCSSを編集してチョコレート色に変更します。文字の色も少し変えます。

base.css
```
/*
 * doc header
 */
.choco-doc-header {
/* background-color: #6f5499; */
  background-color: #2b1506;
  ...
}
.choco-doc-header h1 {
  ...
  /* color: #fff; */
  color: #fdf6f1;
  ...
}
.choco-doc-header p {
/* color: #cdbfe3; */
  color: #f6d9c4;
  ...
}
```
