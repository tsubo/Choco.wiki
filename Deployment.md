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
ドキュメントルートが設定出来ない場合や、Chocoをサブディレクトリにインストールしたい場合は config.phpのwebrootを設定してください。

インストールディレクトリが以下の構成の時
```
document_root
└── choco
    └── webroot
```
config.phpのwebrootを以下の様に設定します。
```
$config['webroot'] = '/choco/webroot';
```

