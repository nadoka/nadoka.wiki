IRC Client Server Program である nadoka さんの 0.10.0 をリリースしました。

古い ruby のバージョンを止めたため、マイナーバージョンを上げています。

systemd から起動する場合、`Type=notify` を使うと `WatchdogSec=5min` などと組み合わせて通信が止まっているのを検出できるようになりました。

[livedoor 天気が2020年7月31日（金）14:00で終了](https://help.livedoor.com/weather/index.html)するため、TenkiBot を作り直しました。
ユーザーからの指定内容が変更になっているので注意してください。

今回も gem install nadoka でインストールできます。
アーカイブ形式のリリースは
https://github.com/nadoka/nadoka/tags
からダウンロードできます。

主な変更点は以下の通りです。

## 変更点

* ruby 2.2 以前のサポートを終了
* `systemd` の `Type=notify` をサポート
* GoogleBot: google calc bot が response error になる場合が増えていたので対応
* TenkiBot: http://weather.livedoor.com/weather_hacks/webservice が終了するため、気象庁からの取得するように再実装 (それにともないユーザーからの指定も city (東京や大阪など) から area (東京都や大阪府など) に変更)
* TitleBot: twitter.com などの対応方法を変更
