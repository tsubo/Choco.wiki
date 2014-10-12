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

