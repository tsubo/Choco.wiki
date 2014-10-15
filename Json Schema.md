JSON Editor
-----------
Chocoの管理画面では[JSON Editor](https://github.com/jdorn/json-editor)というJavascriptのライブラリを使っています。[JSON Schema](http://json-schema.org/)でデータ構造を定義することで、データ編集用のフォームを自動生成します。編集されたデータはJSONデータファイルとして保存されます。

![JSON Editor](https://camo.githubusercontent.com/1d51dc68a789839e809d7546692359305dd726e8/68747470733a2f2f7261772e6769746875622e636f6d2f6a646f726e2f6a736f6e2d656469746f722f6d61737465722f6a736f6e656469746f722e706e67)

#### ディレクトリ構造
```
.
├── schema
│   ├── _SKELETON
│   │   └── _SKELETON.schema.json    JSON Schema雛形
│   └── blog.schema.json             ブログのJSON Schema
│
└── data
    └── blog.json                    ブログのJSONデータファイル
```


JSON Shcema
-----------
[JSON Schema](http://json-schema.org/)とはJSON形式でデータの構造を説明する為の書式です。JSON EditorのJSON Schemaを変更することでブログのデータ項目の追加や変更、削除が行えます。また、JSON Shcemaを追加することで、ブログ以外のJSONデータファイルを作成することができます。

#### JSON EditorのShcema書式
```
{
  "title": "スキーマ名",       <-- スキーマ名 
  "type": "object",           <-- objectで固定
  "properties": {
    "項目名1": {              <-- 項目名
      "propertyOrder" : 1,    <-- 表示順
      "type": "string",       <-- 項目のデータ型(boolean, integer, number, string)
      "format": "email"       <-- HTML5のInputタグのtype属性を指定可能
    },
    "項目名2": {
      "propertyOrder" : 2,
      "type": "string",
      "その他オプション": "オプションの値"  <-- 色々あるのでJson Editorのドキュメントを参照
    }
  }
}
```
詳細は [JSON Editor](https://github.com/jdorn/json-editor)のドキュメントをご参照ください。

* JSON Schemaの変更例は[こちら](https://github.com/tsubo/Choco/wiki/Custome-Field)
* JSON Schemaの追加例は[こちら](https://github.com/tsubo/Choco/wiki/Custome-Post)