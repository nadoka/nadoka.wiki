IRC Client Server Program である nadoka さんの 0.8.3 をリリースしました。

今回も gem install nadoka でインストールできます。
アーカイブ形式のリリースは
https://github.com/nadoka/nadoka/tags
からダウンロードできます。

主な変更点は以下の通りです。

## 変更点

* IRC クライアント側も SSL に対応しました。(gunyoki さん、ありがとうございます。)
  https://github.com/nadoka/nadoka/pull/2
* Google Code Search が終了したので代用として
  http://codesearch.debian.net/ に対応した
  CodeSearchBot を追加しました。
* 437 Nick/channel is temporarily unavailable の時も nick を変更してリトライするようにしました。
* TwitterBot が UserStream をサポートしました。
* TitleBot で Iconv の例外が発生した時に nkf を使うようにしました。
* いくつかの警告が出ることがあったのに対処しました。
