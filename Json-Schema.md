Json Editor
-----------
Chocoの管理画面では[Json Editor](https://github.com/jdorn/json-editor)というJavascriptのライブラリを使っています。Json Schemaでデータ構造を指定することで、データ編集用のフォームを自動生成します。

![Json Editor](https://camo.githubusercontent.com/1d51dc68a789839e809d7546692359305dd726e8/68747470733a2f2f7261772e6769746875622e636f6d2f6a646f726e2f6a736f6e2d656469746f722f6d61737465722f6a736f6e656469746f722e706e67)

#### ディレクトリ構造
```
├── schema
│   ├── _SKELETON
│   │   └── _SKELETON.schema.json    Json Schema雛形
│   └── blog.schema.json             ブログのJson Schema
│
└── data
    └── blog.json                    ブログのJsonデータ
```

Jsonファイル
---------
Chocoではブログの様な管理画面から登録できるデータをjsonファイルとして格納しています。jsonファイルは dataディレクトリに格納されます。ブログのjsonファイルは data/blog.jsonとなります。このファイルは管理画面でブログを編集すると自動的に更新されます。中身は単なるjsonファイルですがエディタで編集しないで、管理画面をご利用ください。

data/blog.json
```
[
    {
        "id": 1,
        "title": "Hello World!",
        "date": "2014-10-01",
        "author": "user1",
        "body": "<p> <img src=\"http:\/\/placekitten.com\/200\/140\"><br>\n<\/p>\n<p>\n\t ようこそ Choco CMS の世界へ！<br>\n<\/p>",
        "body_more": "",
        "category": "choco",
        "tag": "kitten",
        "status": "公開",
        "updated_at": "2014-10-01T10:52:42+09:00",
        "created_at": "2014-10-01T09:07:56+09:00"
    }
    ....
]
```

Json Shcema
-----------
ブログのデータ構造は[Json Shcema](http://json-schema.org/)形式でファイルに定義されています。Json Shemaを変更することでデータ項目の追加や変更、削除が行えます。また、Json Shcemaファイルを追加することで、ブログ以外にもJsonファイルを作成することが可能です。

Json Schemaファイルは schemaディレクトリに格納されています。
```
schema
├── _SKELETON
│   └── _SKELETON.schema.json   Jsonスキーマファイルの雛形
└── blog.schema.json            ブログのJsonスキーマファイル
```

