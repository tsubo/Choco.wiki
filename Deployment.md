サーバへのインストール
--------------------

Chocoディレクトリを wwwサーバへアップロードします。FTPやSCPを使ってアップロードしてください。

wwwサーバで webrootディレクトリを DocumentRootに設定します。 
```
choco_dir
├── config.php
├── controller
├── data
├── index.php
├── model
├── schema
├── vendor
├── view
└── webroot        <---- このディレクトリを DocumentRootに設定します。
```

wwwサーバに Apacheを使っている場合は以下の様な設定になります。
```
DocumentRoot /choco_dir/webroot
```

ChocoではApacheの mod_rewrite機能が使えることが前提となっています。mod_rewriteを有効にして下さい。
Apache以外のhttpサーバをご利用の場合は下記の.htaccessファイルと同等のURLリライト設定を行って下さい。

webroot/.htaccess
```
<IfModule mod_rewrite.c>
RewriteEngine ON
RewriteCond %{REQUEST_FILENAME} !-f 
RewriteRule ^ index.php [QSA,L]
</IfModule>

# Prevent file browsing
Options -Indexes
```

#### DocumentRootが設定出来ない場合
