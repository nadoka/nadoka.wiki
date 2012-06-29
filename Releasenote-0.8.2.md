IRC Client Server Program である nadoka さんの 0.8.2 をリリースしました。

今回から ruby 1.9 対応を始めました。

今回も gem install nadoka でインストールできます。
アーカイブ形式のリリースは
https://github.com/nadoka/nadoka/tags
からダウンロードできます。

主な変更点は以下の通りです。

## 変更点

* ruby 1.9.x 対応のために、ndk 以下と rice/irc.rb でも force_encoding が
  あれば使うようにしました。
* ruby 1.9.x だと SIGINT や SIGTERM で終了しないことがある問題への対処を入れてみました。
  (再現性が 100% ではないので、ちゃんと対処できているかどうかは不明です。)
* rice/irb.rb で 020(RPL_HELLO) などに対応しました。
* 接続時のサーバーメッセージの 020 を無視するようにしました。
* いくつかのプラグインを ruby 1.9.x 対応にしました。
* いくつかのプラグインで内部コードを UTF-8 に変更しました。

## 今後の予定

ruby 1.8.7 の通常のメンテナンスが今月で終了するため、
今回を ruby 1.8.x 対応の最後のリリースにするかもしれません。

参考:
http://www.ruby-lang.org/ja/news/2011/10/07/plans-for-1-8-7/
http://www.ruby-lang.org/en/news/2011/10/06/plans-for-1-8-7/

ruby 1.8.x 対応を終了する場合はバージョンを 0.9 系に上げる予定です。
