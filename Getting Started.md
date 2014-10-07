要求事項
-------
- PHP 5.4+ が使えること
- Apacheで mod_rewriteが使えること。もしくは同等の機能があること。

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
```
cd your_choco_dir/webroot
php -S localhost:8000
```

wwwブラウザで http://localhost:8000 を表示

ディレクトリ構成
---------------
```
.
├── controller
├── data
├── model
├── schema
├── vendor
├── view
│   ├── layout
│   ├── page
│   └── partial
└── webroot
    ├── assets
    ├── img
    └── theme
```
|ディレクトリ|内容     |
| --------- | ------- |
|controller |URLに対する処理を記述したPHPファイルを格納。Chocoのカスタマイズ時に使用。|
|data       |ブログデータを格納するjsonファイルを格納。|
|model      |jsonファイル、画像ディレクトリを取り扱うPHPファイルを格納。Chocoのカスタマイズ時に使用。|
|schema     |jsonファイルの構造定義ファイルを格納。Chocoのカスタマイズ時に使用。|
|vendor     |Chocoを構成するPHPライブラリを格納。|
|view       |サイトのページおよびテンプレートファイルを格納。|
|　layout   |レイアウト関連のテンプレートを格納。|
|　page     |サイトのページファイルを格納。|
|　partial  |ヘッダやフッタ等の共通部品テンプレートを格納。|
|webroot    |サイトのドキュメントルート。|
|　assets   |CSS, Javascriptを格納。|
|　img      |画像、PDFファイルを格納。|
|　theme    |テーマファイルを格納。|

設定
----

ブログ
-----

ページの作成
-----------

メニューの変更
-------------




