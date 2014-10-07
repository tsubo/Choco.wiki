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
|controller |リクエストされたURLに対する処理のPHPファイルを格納。Chocoをカスタマイズする時に使用。|
|data       |ブログデータを格納しているjsonファイルを格納。|
|model      |jsonファイル、画像ディレクトリを取り扱うPHPファイルを格納。Chocoをカスタマイズする時に使用。|
|schema     |ブログデータを格納するjsonファイルの構造を定義。Chocoをカスタマイズする時に使用。|
|vendor     |Chocoを構成するPHPライブラリを格納。|
|view       ||
|　layout   ||
|　page     ||
|　partial  ||
|webroot    ||
|　assets   ||
|　img      ||
|　theme    ||

設定
----

ブログ
-----

ページの作成
-----------

メニューの変更
-------------




