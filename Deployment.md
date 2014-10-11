サーバへのインストール
--------------------

* Chocoディレクトリを wwwサーバへアップロードします。  
  FTPやSCPを使ってアップロードしてください。
* httpdサーバで webrootディレクトリを DocumentRootに設定します。 
```
Choco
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
