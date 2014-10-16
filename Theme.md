テーマ
------

Chocoでは設定ファイル(config.php)でBootstrapのテーマ(CSS)を切り替えることが出来ます。
テーマを切り替えることで、フォントや背景色、ボタン等デザインを変更することが出来ます。
デフォルトで[Bootswatch](http://bootswatch.com/)で公開されている16のテーマをご利用いただけます。

config.php
```
/*-----------------------------------------------------------------------------
 * theme
 *----------------------------------------------------------------------------*/
$config['theme'] = 'default';
// $config['theme'] = 'cerulean';
// $config['theme'] = 'cosmo';
// $config['theme'] = 'cyborg';
// $config['theme'] = 'darkly';
// $config['theme'] = 'flatly';
// $config['theme'] = 'journal';
// $config['theme'] = 'lumen';
// $config['theme'] = 'paper';
// $config['theme'] = 'readable';
// $config['theme'] = 'sandstone';
// $config['theme'] = 'simplex';
// $config['theme'] = 'slate';
// $config['theme'] = 'spacelab';
// $config['theme'] = 'superhero';
// $config['theme'] = 'united';
// $config['theme'] = 'yeti';
```

テーマ関連ファイルは webroot/theme ディレクトリに格納されています。
```
webroot/theme/
├── cerulean
├── cosmo
├── cyborg
├── darkly
├── default
├── flatly
├── journal
├── lumen
├── paper
├── readable
├── sandstone
├── simplex
├── slate
├── spacelab
├── superhero
├── united
└── yeti
```

おすすめのBootstrapテーマサイト
-----------------------------
- [WrapBootstrap](https://wrapbootstrap.com) - Bootstrapのテーマ・テンプレートストア
- [Creative Market](https://creativemarket.com/themes/bootstrap) - テーマや写真素材等のストア。Bootstrapのテーマコーナ有り
- [ThemeForest](http://themeforest.net) - テーマのストア。Bootstrapをキーワードにして検索
