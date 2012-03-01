! 0.7.9

!! 注意

TranslateBot は Google Translate API が有料化されたため
Google のエラーが出ます。

!! 変更点

* ドキュメントに github の URL を追加しました。
* google bot で google suggest に対応しました。

! 0.7.8

!! 注意

google calc bot を使う場合は User-Agent を適当に設定してください。
google の仕様が変わったのか、User-Agent なしや w3m からのアクセスなどでは
計算結果を含まなくなったためです。

!! 変更点

* GoogleBot は open-uri に任意のヘッダを指定できるようになりました。
* twitterbot が新しいAPIを使うように更新されました。
* xibot の機能が増えました。
* いくつかの bot が増えました。

git に移行して ChangeLog を使わなくなったため、
詳細は github の履歴を見てください。

!! お願い

git に移行して ChangeLog を使わなくなったため、
リリース手順や ChangeLog の代わりをどうするのが
良いのかがまだ決まっていません。
何か良い方法があれば教えてください。

レポジトリなどを
https://github.com/nadoka/nadoka
に移行したので、Wiki も
http://wiki.fdiary.net/NadokaWiki/ から
https://github.com/nadoka/nadoka/wiki に
移行予定です。
移行を手伝っていただける方を募集します。

その他 ruby 1.9.x 対応なども進んでいないので
手伝っていただける方を募集します。

! 0.7.7

!! 注意

開発レポジトリを rubyforge.org の subversion から
https://github.com/nadoka/nadoka に移行しました。

!! 変更点

* REOPLIST (IRCnet で /mode チャンネル +R で見える) に対応しました。
* OpenSearchBot で数値に3桁ごとの「,」を入れるようにしました。

! 0.7.6

!! 注意

* GoogleBot の google code が Google codesearch 側の変更の影響で使えなくなっていたので、 URI を出すだけにしました。
* 結果 (件数のみ) も必要なら代わりに OpenSearchBot で Google Code Search Data API (Deprecated) を使ってください。

!! 変更点

* 改行が CRLF になっていたファイルがあったのを LF のみに統一しました。
* 数字で始まる nickname が見えていなかった問題を修正しました。
* OpenSearchBot を追加しました。
* TenkiBot で「...」以降を削るようにしました。
* Nadoka::NDK_Bot#bot_init_utils メソッドを追加しました。
** initialize に入れると以前のバージョンと非互換になる bot の共通処理を入れていく予定です。
** 現在は実験的なものなので、 #bot_init_utils の互換性は保証しません。

! 0.7.5
[\r\n]の混入チェックのため、動かなくなっている bot があるかもしれないので、以前のバージョンで動いていたはずの bot のメッセージが、バージョンアップ後に出なくなった場合はログをチェックして NDK_InvalidMessage になっていないか、確認してみてください。

!! en
* Check [\r\n] in message to avoid to send malformed messages to server.
* Update Servers.
* TwitterBot and XiBot added.
* GoogleBot supports more searchers.
* Some bots fix bugs caused by '>' in iso-2022-jp messages.
* Fix bug of IPv6 clients messages.
!! ja
* [\r\n]の混入をチェックするようにした。
** 改行より後が変なメッセージとしてサーバに送られてしまうのを防ぐため。
* Serversを更新した。
* TwitterBotとXiBotが追加されました。
* GoogleBotが対応するsearcherが増えました。
* いくつかのbotでiso-2022-jpの日本語のバイト列に「>」が含まれるときに問題が起きていたのを修正しました。
* IPv6のクライアントからのメッセージが見えないことがあったのを修正しました。

! 0.7.2
!! ja
* plugins/googlebot.nb が Google AJAX Search API を使うようになりました。
** soap4rの代わりにjsonが必要になりました。
** Google SOAP Search APIがもう使えなくなってしまったため、0.7.1以前の googlebot はもう使えません。
* 「Client_server_port = nil」でlisten しないで動くようになりました。
!! en
* plugins/googlebot.nb uses Google AJAX Search API.
** It requires json instead of soap4r.
** Because Google SOAP Search API is No Longer Available now.
** see http://googlecode.blogspot.com/2009/08/well-earned-retirement-for-soap-search.html
* No listen mode added. (Client_server_port = nil)

! 0.7.1
!! ja
* SSLサポート追加
* on_server_connectedフック追加
* identifynickservボット追加
* Primitive_Filter追加
* --daemonオプション追加
* その他バグ修正や機能拡張
!! en
* support SSL
* add on_server_connected
* add identifynickserv.nb
* add Primitive_Filter
* add --daemon option
* and fix bugs and enhancements
