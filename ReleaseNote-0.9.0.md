IRC Client Server Program である nadoka さんの 0.9.0 をリリースしました。

今回も gem install nadoka でインストールできます。
アーカイブ形式のリリースは
https://github.com/nadoka/nadoka/tags
からダウンロードできます。

久しぶりのリリースになってしまいましたが、前回の予告通り今回から
ruby 1.9.3 以降がサポート対象になります。

ruby 2.0.0 との組み合わせは HUP シグナルによる設定の再読み込みが
出来ずに終了してしまうという既知の問題があるため、 ruby 1.9.3 か
ruby 2.1.0 以降を推奨します。

主な変更点は以下の通りです。

## 変更点

* TitleBot: nbsp (U+00A0) を半角スペース (U+0020) に置き換えるようにしました。
* TitleBot: nokogiri の入っている環境で `og:title` が複数存在するページで1個目だけとってくる処理がうまく動いていなかったのを修正しました。
* TitleBot: ISO-2022-JP で URL の前に「消」などがあると他の bot へのメッセージと誤認識して無視していたのを修正しました。
* `ENV['USER']` が設定されている時のエラーを修正しました。
   (shugo さん、ありがとうございます。)
  https://github.com/nadoka/nadoka/pull/5
* google bot の google calc が動かなくなっていたのを修正しました。
* `--pid` オプションが追加されました。
  (tekezo さん、、ありがとうございます。)
  https://github.com/nadoka/nadoka/pull/7
* TitleBot: `open-uri` での `read` で `Tempfile` が作成されないような小さな画像ファイルで `(unknown image format)` になっていたのを修正しました。
  https://github.com/nadoka/nadoka/issues/8
* CRubyBot が追加されました。
* TitleBot: github で iso-2022-jp に変換する時に化ける文字を除去していた処理が不要になったので、削除しました。
* `265,RPL_LOCALUSERS 266,RPL_GLOBALUSERS` を追加しました。
* TitleBot: nokogiri が有効な時に空の `og:title` を無視できていなかったのを修正しました。
* ...この上に追加...