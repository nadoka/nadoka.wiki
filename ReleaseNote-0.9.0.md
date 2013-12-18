IRC Client Server Program である nadoka さんの 0.9.0 をリリースしました。

今回も gem install nadoka でインストールできます。
アーカイブ形式のリリースは
https://github.com/nadoka/nadoka/tags
からダウンロードできます。

主な変更点は以下の通りです。

## 変更点

* TitleBot: nbsp (U+00A0) を半角スペース (U+0020) に置き換えるようにしました。
* TitleBot: nokogiri の入っている環境で `og:title` が複数存在するページで1個目だけとってくる処理がうまく動いていなかったのを修正しました。
* TitleBot: ISO-2022-JP で URL の前に「消」などがあると他の bot へのメッセージと誤認識して無視していたのを修正しました。
* ...この上に追加...