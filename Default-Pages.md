Chocoのページファイルは view/pageディレクトリ以下に格納されています。  
インストール直後のページは以下の通りです。

```
view/page
├── admin
│   ├── index.html.twig        管理画面ダッシュボード
│   ├── image
│   │   └── index.html.twig    画像一覧
│   ├── json
│   │   ├── data.html.twig     データ編集（ブログ記事）
│   │   └── index.html.twig    データ一覧（ブログ記事一覧）
│   └── login.html.twig        ログイン
├── blog
│   ├── index.atom.twig        ブログ記事Atom配信
│   ├── index.html.twig        ブログ記事一覧
│   └── post.html.twig         ブログ記事
├── 404.html.twig              Not Found
├── _SKELETON.html.twig        ページ雛形
├── contact.html.twig          お問い合わせ
├── index.html.twig            ホーム（トップページ）
└── page.html.twig             ページ（サンプル）
```


ページファイルの場所とURLの関係
-----------------------------

ページファイルの場所           | URL
-----------------------------|------------------
view/page/index.html.twig    | /
view/page/page.html.twig     | /page
view/page/contact.html.twig  | /contact
view/page/404.html.twig      | 存在しないURLの時

- admin, blogディレクトリ以下のページファイルとURLの紐付けは、Slimフレームワークの Routing機能でプログラミングしている為、一概に上記の様な関係になるとは限りません。
- admin, blogディレクトリ以下のファイル構成は変更しないでください。
