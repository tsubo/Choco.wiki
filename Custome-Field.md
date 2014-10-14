ブログ入力項目の変更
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
