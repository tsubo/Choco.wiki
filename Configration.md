設定
====

config.php - 設定ファイル

###サイト設定
| キー | 値 |
| ---- | --- |
| webroot | webrootディレクトリをドキュメントルートに設定出来ない時、webrootディレクトリのパスを指定。 |
| site_title | HTMLの<title>タグに指定する文言を指定。 |
| theme | テーマファイルを指定。 |

###ブログ設定
| キー | 値 |
| ---- | --- |
| title | ブログのタイトル |
| subtitle | ブログのサブタイトル |
| limit_per_page | ブログの記事一覧で表示する件数 |

###メール設定（問い合わせフォームの送信設定）
| キー | 値 |
| ---- | --- |
| host | smtpサーバ名 |
| port | ポート番号 |
| encryption | smtpサーバに google mailを使用する時に必要。'ssl' or 'tls' |
| user | smtp認証ユーザ |
| password | smtp認証パスワード |
| from | 送信者アドレス |
| to | 宛先アドレス |
