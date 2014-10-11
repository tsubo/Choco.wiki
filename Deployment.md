サーバへのインストール
--------------------

* Chocoディレクトリを wwwサーバへアップロードします。  
  FTPやSCPを使ってアップロードしてください。
* wwwサーバで webrootディレクトリを DocumentRootに設定します。 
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
