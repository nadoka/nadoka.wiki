IRC Client Server Program である nadoka さんの 0.8.4 をリリースしました。

今回も gem install nadoka でインストールできます。
アーカイブ形式のリリースは
https://github.com/nadoka/nadoka/tags
からダウンロードできます。

主な変更点は以下の通りです。

## 変更点

* sslのnadokaにnon-sslの接続がくるとnadokaごとこけるので、その対策。
  (gunyoki さん、ありがとうございます。)
  https://github.com/nadoka/nadoka/pull/3
* nadoka_fatal_error が .gitignore に追加されました。
  (このファイルがカレントディレクトリに作られるのはうれしくないという話もありますが。)
* TitleBot: eucjp-ms は iconv の実装によって使えたり使えなかったりするため、
  euc-jp 系は NKF で変換されるようになりました。
* TitleBot: 数値文字参照がデコードされるようになりました。
  (さらに WAVE DASH は FULLWIDTH TILDE に変換されます。)
* TwitterBot: 文字実体参照がデコードされるようになりました。
