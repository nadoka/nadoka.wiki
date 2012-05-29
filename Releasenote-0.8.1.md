IRC Client Server Program である nadoka さんの 0.8.1 をリリースしました。       
                                                                                
プラグインの更新が主で基本的には大きな変化はありません。                        
                                                                                
今回も gem install nadoka でインストールできます。                              
アーカイブ形式のリリースは                                                      
https://github.com/nadoka/nadoka/tags                                           
からダウンロードできます。                                                      

変更点は以下の通りです。

!! 変更点

* 全般                                                                          
  * README ファイルを org 記法から markdown 記法に変更しました。                
  * gitolite を参考にして、バージョンに git describe を使えたら使うように       
    しました。                                                                  
  * nokogiri の中などで問題が起きることがあったので、                           
    nadoka.rb で String#force_encoding がなければ定義するのを止めて、           
    ndk/config.rb では force_encoding が定義されているときだけ                  
    使うようにしました。                                                        
* plugins                                                                       
  * googlebot: amazon.co.jp の URL は短くするようにしました。                   
  * titlebot: Wikipedia など User-Agent がないとタイトルがうまく                
    とれないサイトがあるので、オプションでヘッダを指定出来るように              
    しました。                                                                  
  * titlebot: utf-8 なサイトで不正なバイト列が混ざっていることが                
    意外と多いようなので、 iconv よりも nkf を優先して使うように                
    しました。                                                                  
  * titlebot: twitter.com では出来るだけツイートの内容を                        
    とってくるようにしました。                                                  
