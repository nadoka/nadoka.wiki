IRC Client Server Program である nadoka さんの 0.8.4 をリリースしました。

今回も gem install nadoka でインストールできます。
アーカイブ形式のリリースは
https://github.com/nadoka/nadoka/tags
からダウンロードできます。

主な変更点は以下の通りです。

## 非互換

TitleBot の機能変更に伴い `:nkf` オプションのデフォルト値を変更しました。
`--numchar-input` を含む設定をしている場合は `--numchar-input` を削除してください。
残ったままでも致命的な問題はありませんが、たとえば `&#38;#38;` が二重に処理されて `&` になるということがおきます。

## 変更点

* sslのnadokaにnon-sslの接続がくるとnadokaごとこけるので、その対策。
  (gunyoki さん、ありがとうございます。)
  https://github.com/nadoka/nadoka/pull/3
* nadoka_fatal_error が .gitignore に追加されました。
  (このファイルがカレントディレクトリに作られるのはうれしくないという話もありますが、
  そこは変わっていません。)
* TitleBot: eucjp-ms は iconv の実装によって使えたり使えなかったりするため、
  euc-jp 系は NKF で変換されるようになりました。
* TitleBot: CGI.unescapeHTML するようになりました。
  (ruby 1.8.7 では `$KCODE="UTF8"` なら U+100 から U+FFFF の範囲も変換されます。)
* TitleBot: さらに WAVE DASH は FULLWIDTH TILDE に変換されるようになりました。
* TitleBot: 上記の変更に伴い、 `:nkf` オプションのデフォルト値から `--numchar-input` を削除しました。
* TwitterBot: 文字実体参照がデコードされるようになりました。
* TitleBot: Open Graph protocol の `og:title` をサポートしました。
* TenkiBot: [お天気Webサービス（Livedoor Weather Web Service / LWWS）](http://weather.livedoor.com/weather_hacks/webservice)が
  [RSS形式での情報提供を終了](http://weather.livedoor.com/help/restapi_close)したため、
  JSON形式を使うように変更しました。
* TitleBot: `<link rel="canonical" href="...">` をサポートしました。
* GithubIssuesBot: github の issues の更新を通知する bot を追加しました。
