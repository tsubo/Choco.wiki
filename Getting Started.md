要求事項
-------
- PHP 5.4+ が使えること
- Apacheで mod_rewriteが使えること。もしくは同等の機能が使えること。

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

ブログ
-----
ブログ記事の編集は管理画面から行えます。  
ログインすると管理画面が使えるようになります。  
User/Passwordは config.php内で指定します。

ページの作成
-----------
ページを作成するには view/pageディレクトリに .html.twigファイルを作成します。  



メニューの変更
-------------




