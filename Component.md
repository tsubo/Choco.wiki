Chocoは主に以下のコンポーネントで構成されています。  

コアコンポーネント
----------------
#### [Slim](http://www.slimframework.com/)フレームワーク
ChocoはPHPのシンプルなマイクロフレームワーク [Slim](http://www.slimframework.com/) をサーバサイドの基盤として使用しています。PHPが出来る方であれば、比較的簡単に機能を追加することが出来ます。[composer](https://getcomposer.org/)を使って流通してるPHPのパッケージライブラリを組み込むことが可能です。

#### [Twig](http://twig.sensiolabs.org/)テンプレート
ChocoはPHPのテンプレートエンジンに [Twig](http://twig.sensiolabs.org/) を使用しています。既に基本レイアウト、ヘッダ、フッタ、サイドバー等のテンプレートファイルが組み込まれてておりますが、自由に修正、拡張が可能です。

#### [Bootstrap](http://getbootstrap.com/)
Chocoはフロントエンドのフレームワーク（HTML,CSS,JS）に [Bootstrap](http://getbootstrap.com/) を使用しています。レスポンシブデザインに対応している為、PC、タブレット、スマートフォンで表示可能なサイトが構築できます。また、流通しているBootstrapベースのテーマを組み込んでコーディングすることで、クォリティーの高いサイトを簡単に作成することが可能です。

その他のコンポーネント
--------------------
#### [Json Editor](https://github.com/jdorn/json-editor)
管理画面のデータ入力フォーム（ブログ編集画面）をJson Schemaファイルから自動生成するにの使用

#### [SCEditor](http://www.sceditor.com/)
管理画面のデータ入力フォーム（ブログ編集画面）でHTMLのWYSIWYGエディタとして使用

#### [Swift Mailer](http://swiftmailer.org/)
お問い合わせフォームのメール送信機能として使用

#### [knp-componens](https://github.com/KnpLabs/knp-components)
一覧画面でページングを行うライブラリ


