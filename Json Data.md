JSON Editor
-----------
Chocoの管理画面では[JSON Editor](https://github.com/jdorn/json-editor)というJavascriptのライブラリを使っています。JSON Schemaでデータ構造を定義することで、データ編集用のフォームを自動生成します。編集されたデータはJSONデータファイルとして保存されます。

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

ブログ入力項目の変更例
--------------------
ここでは、blog.schema.jsonを変更してブログの入力項目を変更する方法をご紹介します。
* 天気を入力する項目を追加
* カテゴリを文字列入力から選択式に変更

blog.schema.json
```
{
  "title": "blog",
  "type": "object",
  "properties": {
    ...
    "weather": {              <-- 天気を追加
      "propertyOrder" : 14,
      "type": "string",       <-- 文字列
      "enum": [               <-- 選択式
        "晴れ",
        "くもり",
        "雨",
        "雪"
      ]
    },
    "category": {
      "propertyOrder" : 100,
      "type": "string",       <-- 末尾にカンマの追加を忘れずに
      "enum": [               <-- 選択式にする為に追加
        "ブログ",
        "お知らせ",
        "キャンペーン",
        "イベント"
      ]
    }
}
```
変更後に管理画面のブログ編集画面で確認します。  
もし、編集画面で全項目が表示されない場合は JSON Schemaの記述ミスがあると思われます。[JSON Schema syntax validation](https://json-schema-validator.herokuapp.com/syntax.jsp)でチェックしてください。

JSON Schemaの追加例
------------------
ここでは、JSON Schemaを追加して管理画面から料理のレシピを登録する方法をご紹介します。また、登録したレシピを画面に表示する方法も一緒に紹介します。

#### ①雛形ファイルをコピーして新しいSchemaファイルを作成
schemaディレクトリに移動して_SKELETONディレクトリにある_SKELETON.schmea.jsonファイルをコピーし、recipe.schema.jsonファイルを作成します。
```
cd schema
cp _SKELETON/_SKELETON.schema.json recipe.schema.json
```

#### ②管理画面でrecipeを確認
この段階で管理画面左にあるデータメニューにrecipeが表示されます。
recipeメニューをクリックすると、データ一覧がまだ１件もデータが無い状態で表示されます。

データ一覧画面で'New'ボタンをクリックするとレシピの編集画面が表示されます。この段階では雛形のSchemaに定義してあるsome_property1, some_property2という入力項目がありますし、見出しも'skeleton'になっています。まだ、データは入力しないでください。

#### ③Schemaファイルを編集
雛形からコピーした recipe.schema.jsonをレシピ様に修正します。
* title を変更
* some_property1, some_property2を削除
* categoryを選択式に変更
* 以下の項目を追加 
 
項目名|データ型|内容             |入力チェック
------|-------|----------------|------------
写真  |string | 写真のURLを記入  | 必須
概要  |string | 概要をHTMLで記入 | 必須
材料  |string | 材料をHTMLで記入 | 必須
手順  |string | 手順をHTMLで記入 | 必須

recipe.schema.json
```
{
  "title": "レシピ",            <-- titleを変更
  "type": "object",
  "properties": {
    "id": {...},
    "title": {...},
    "写真": {
      "propertyOrder" : 10,
      "type": "string",
      "minLength": 1           <-- 1文字以上入力（必須入力）
    },
    "概要": {
      "propertyOrder" : 11,
      "type": "string",
      "format": "html",        <-- HTMLを入力
      "options": {
        "wysiwyg": true        <-- WYSIWYGエディタを使う
      },
      "minLength": 1
    },
    "材料": {
      "propertyOrder" : 11,
      "type": "string",
      "format": "html",
      "options": {
        "wysiwyg": true
      },
      "minLength": 1
    },
    "手順": {
      "propertyOrder" : 11,
      "type": "string",
      "format": "html",
      "options": {
        "wysiwyg": true
      },
      "minLength": 1
    },
    "category": {
      "propertyOrder" : 100,
      "type": "string",
      "enum": ["肉", "魚", "野菜", "たまご", "ご飯", "麺", "パン", "スープ", "デザート"]
    },
    "tag": {...},
    "status": {...},
    "updated_at": {...},
    "created_at": {...}
  }
}
```
※Chocoでは以下の項目は管理画面で使用している為、必須となります。削除しないでください。  
id, title, category, tag, status, update_at, created_at

変更後に管理画面のレシピ編集画面で確認します。新しく追加した項目が表示されるはずです。
もし、編集画面で全項目が表示されない場合は JSON Schemaの記述ミスがあると思われます。[JSON Schema syntax validation](https://json-schema-validator.herokuapp.com/syntax.jsp)でチェックしてください。

#### ④レシピの画像保存領域を作成
webroot/imgディレクトリに移動して、recipeディレクトリを作成します。recipeディレクトリを作成することで、ブログやページで使用する画像とレシピの画像を分けて管理することができます。
```
cd webroot/img
mkdir recipe
```
この段階で管理画面左にある画像メニューにrecipeが表示されます。
recipeメニューをクリックすると、画像一覧がまだ１件も画像が無い状態で表示されます。この画面でレシピの写真をアップロードすることができます。

#### ⑤管理画面でレシピを入力
#### ⑥Routing処理を追加
#### ⑦レシピページを作成
#### ⑧メニューにレシピを作成

