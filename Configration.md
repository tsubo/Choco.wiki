config.php - 設定ファイル
====

###サイト設定
| キー | 値 |
| ---- | --- |
| webroot | webrootディレクトリをドキュメントルートに設定出来ない時、<br>webrootディレクトリのパスを指定。 |
| site_title | HTMLの titleタグに指定する文言を指定。 |
| theme | テーマファイルを指定。 |

###ブログ設定
| キー | 値 |
| ---- | --- |
| title | ブログのタイトル |
| subtitle | ブログのサブタイトル |
| limit_per_page | ブログ記事一覧に表示するMAX件数 |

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

###Admin設定（管理者画面）
| キー | 値 |
| ---- | --- |
| users | ログインユーザ名とパスワードを指定。配列で複数指定可能。<br>**必ずデフォルト設定を変更してください。** |
| limit_per_page_json | jsonデータ（ブログ）一覧に表示するMAX件数 |
| limit_per_page_image | 画像一覧に表示するMAX件数 |
| upload_max_file_size | アップロード可能なファイルサイズの上限（byte） |

###Slim Framework設定
| キー | 値 |
| ---- | --- |
| debug | デバッグモード。画面にエラー内容を表示するかどうか。<br>**本番環境では false に設定してください。** |
| log.enabled | デバッグログをhttpdのログに出力するかどうか。<br>**本番環境では false に設定してください。** |

###Twig Template設定
| キー | 値 |
| ---- | --- |
| debug | デバッグモード。画面にエラー内容を表示するかどうか。<br>**本番環境では false に設定してください。** |

