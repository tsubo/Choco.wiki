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
