IRC Client Server Program である nadoka さんの 0.8.5 をリリースしました。

今回も gem install nadoka でインストールできます。
アーカイブ形式のリリースは
https://github.com/nadoka/nadoka/tags
からダウンロードできます。

主な変更点は以下の通りです。

## 変更点

* TitleBot: amazon.co.jp の URL が長過ぎて切れてしまうことがあるため、 GoogleBot と同様に短縮するようになりました。
* TitleBot: twitter は最初の tweet-text だけ見るようにしました。
* rice/irc.rb: 333 RPL_TOPICWHOTIME を追加しました。
* TitleBot: OpenURI.redirectable? を上書きして https へのリダイレクトを許可するようにしました。グローバルな変更なので、他の bot などにも影響します。
* TitleBot: github の og:title は title よりも情報が少ないので、無視するようにしました。
* TitleBot: 処理を分ける基準のホスト名をリダイレクト後のものを使うようにしました。
* TitleBot: slashdot.jp の story の URL も短縮するようにしました。
* TitleBot: iconv がない場合は encode を使うようにしました。(ruby 2.0.0 対応のため)
* GoogleBot: Google 側の HTML の変更で電卓機能が一部使えなくなっていたのを修正しました。
* GithubIssuesBot: User-Agent が必須になっていたので追加しました。
  http://developer.github.com/v3/#user-agent-required
* GithubIssuesBot: 例外発生時のメッセージを改善しました。
* .travis.yml, check-syntax.rb: Travis CI で ruby -c ぐらいは ruby 1.8.7,1.9.3,2.0.0 のすべてで問題が無いことをチェックするようにしました。
* README.md: Build Status などを追加しました。