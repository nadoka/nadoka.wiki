## nadokarc の書き方
nadokaさんを動かすには、とても鬱陶しい設定ファイルを書く、という試練があります。
とはいえ、すでに nadokarc というサンプルの設定ファイルがあるので、それをコピペすればあまり問題ないかと思います。

設定ファイルは「Rubyプログラム」になっています。Ruby を知らない方は、設定ファイルを書くついでに Ruby も学んでみませんか？ 
### 大枠
設定ファイルは、次のようになっています。
``` ruby
class NADOKA_Config < Nadoka::NDK_ConfigBase

... (Like something) ...

end
```
この、なんか(Like something)の部分を、自分の色に書き換えることになります。
英語でなんかぐちゃぐちゃ書いてありますけど、まぁそんなの無視しましょう。

各行の '#' が書いてあるところ以降はコメントになります。これを利用して、この設定を書いたとき何を思っていたか、とかその日の献立、心に温めているポエムなどを書いておくとあとで参考になったりならなかったりします。

でも、日本語のコメントを書くとあんまり嬉しくないかもしれません。日本語を書く場合は文字コードを JIS にしておくといいような気がします。私は試したことがないんでよく知りません。
###一般的な設定

最初に、まずこんな設定があります。
``` ruby
###############################################
# System setting
Setting_name = 'IRCNet'

# 0: quiet
# 1: ch log only
# 2: normal
# 3: debug
Loglevel = 2
```
Setting_name というのは、この設定ファイルの名前です。なんでもいいです。好きにしてください。好きな人の名前とかでもいいですが、人に見られると恥ずかしいかもしれません。

Loglevel というのは、どんなふうにログをとりますか、っていうことなんですが、何も考えずに 2 にしておきましょう。

そもそもログって知ってますか？　丸太のことです。
###クライアントサーバの設定

しちめんどくさそうなのが出てきました。
``` ruby
###############################################
# client server setting
Client_server_port = 6667
Client_server_host = nil # You can specify binding host(interface)
Client_server_pass = 'NadokaPassWord'
Client_server_acl  = nil
```
nadokaさんはサーバプログラムです。なので、どんなふうにクライアントを待つかを設定しなければなりません。これは、その設定を行います。

この場合ですと、ポートを 6667、インターフェースは特に指定しない、パスワードは 'NadokaPassWord'、ACL（接続制限）の設定はしない、というふうになっています。

ここで気にしないといけないのはポート番号とパスワードくらいですが、ポート番号はあいている番号で、接続できるところならどこでもいいんじゃないでしょうか。パスワードは、クライアントが nadokaさんに接続するとき、覚えてないといけないので気をつけてください。パスワードを nil にしておくと、パスワードでの認証を行いません。

Client_server_acl は、アクセス制限を記述することができるんですが、これが必要な人は、drb/acl.rb でも見てがんばって設定してください。
``` ruby
Client_server_acl = %q{  # ACL must be string
  deny all
  allow 192.168.1.1
  allow 192.168.2.0/24
}
```
こんなふうに書いてあった場合、192.168.1.1 のクライアントと、192.168.2.* のクライアントからの接続しか許さなくなります。

###IRCサーバの設定

また長いです。
``` ruby
###############################################
# server setting

# IRCnet servers from
#   http://www.ircnet.ne.jp/servers.html
Servers = [
  { :host => 'irc.ircnet.ne.jp',
    :port => (6660 .. 6669),      # default: 6667
    :pass => nil,                 # default: nil
  },
  { :host => 'irc.livedoor.ne.jp',
    :port => (6660 .. 6669),
    :pass => nil,
  },
  { :host => 'irc.media.kyoto-u.ac.jp',
    :port => (6660 .. 6669),
  },
  { :host => 'irc.huie.hokudai.ac.jp',
    # without :port, use 6667 as default port
  },

  # IPv6 Sample
  # { :host => 'irc6.ircnet.ne.jp',
  #   :port => 6667
  # }
]
```
ここでは、どの IRC サーバにつなぎに行くかを決めます。

:host => ホスト ってなってるのは、サーバ名を記述します。

:port => ポート ってのは、ポート番号を記述します。(x..y) ってのは、ポート番号に xからyまでの番号を使うってことになります。

:pass => パスワード ってのは、そのサーバに接続するときに必要になるパスワードを記述します。

ここで複数設定しておくと、接続時 nadokaさんが勝手にどっかを選んで接続してくれます。また、接続が切れたとき、ほかのどこかのサーバに接続しなおしてくれます。
###ユーザ情報などの設定

今度はわかりやすいです。
``` ruby
###############################################
# userinfo
User     = ENV['USER'] || ENV['USERNAME'] || 'nadokatest'
Nick     = ENV['USER'] || ENV['USERNAME'] || 'ndk_nick'
Hostname = Socket.gethostname
Realname = 'test bot on nadoka'

Away_Message = 'away'

# If this item is String, your nick will
# be that when no clients are connected.
Away_Nick    = nil

Quit_Message = 'bye! / quit nadoka'
```
User は、あなたの名前、Nick はあなたのIRC上でのニックネーム、ほかはどうでもいいや。

Nick が一番重要かもしれません。Nick の設定に、なんかぐちゃぐちゃ書いてますが、そのままでも多分うまくいくんじゃないでしょうか。うまくいかなかったとき、Nick = 'nantoka' って自分の好きな nick を設定してください。

Away_Nick は、クライアントがひとつも接続されていないときのステータスとしてどういう状況であるかを示すためのものです。まぁどうでもいいでしょう。

Away_Nick を設定しておくと、クライアントがひとつも接続されていないときに Away_Nick になります。

Quit_Message は nadokaさんが終了するときにサーバに「さよなら～」の代わりにいう言葉です。多分、あなたは見ることがないと思うので、どうでもいいんじゃないでしょうか。
###チャンネル情報

書き方がめんどうくさいかも。
``` ruby
###############################################
# channel info

# log filename foramt
#  ${setting_name} : Setting name
#  ${channel_name} : Channel name
#  %? : Time#strftime format(see ruby reference)
#
Default_log = '${setting_name}-${channel_name}-%y%m%d.log'
System_log  = '${setting_name}-system.log'

Channel_info = {
  '#nadoka' => {
    # timing
    #  :startup / when nadoka start up
    #  :login   / when user login
    #  otherwise nadoka won't login automatically
    :timing  => :startup,
    :log     => '${setting_name}-nadoka-chan-%y%m%d.log',
    # :part_message => "bye bye"
  },
}

Backlog_Lines = 20
Log_TimeFormat= '%y/%m/%d-%H:%M:%S'
```

ここでは基本的に２つの設定を行います。「どんなふうにログを保存」して、「どんなふうなチャンネルに入ったりするか」です。

ログの保存で一番大切なのが、「なんというファイル名に保存するか」です。

まぁ、見れば大体わかりますかね。
###ディレクトリの設定
``` ruby
###############################################
# Directory
Log_dir     = './log'

Plugins_dir = './plugins'
# You can set Plugins_dir as Enumerable object.
# ex: ['./dir1', './dir2', ...]
```
ログを保存するためのディレクトリを Log_dir、bot ファイルを押し込むディレクトリを Plugins_dir で指定します。
###bot の設定
``` ruby
###############################################
# Bots
BotFiles = [
  # File names of bot description file to load under Plugins_dir
  #
  # 'samplebot',
  # 'opshop',
  # 'sixamo',
  #
  # If this value is false value(BotFiles = false), bot files are auto
  # loaded with BotConfig(ex: :BotName1 is listed, load botname1)
  #
]

BotConfig = {
  # # make a BotName1 instance with configuration
  # :BotName1 => {
  #   :set_x => x,
  #   :set_y => y,
  #   ...
  # },
  #
  # # If config is Array, make two BotName2 instance with each config
  # :BotName2 =>
  #   [
  #     {config1},
  #     {config2},
  #   ],
  #
  # # If no config, loaded bot class (ex: BotName3) is instantiate with no config
  #
}
```
bot を使いたいときは BotFiles に bot プログラムが記述されているファイルのファイル名を並べます。

設定が必要な bot の場合、BotConfig にその設定をします。設定の書き方は bot によってさまざまなので、bot の作者さんにお問い合わせください（と逃げる）。
###その他
``` ruby
Privmsg_Filter = nil
Notice_Filter  = nil
```
マニア向けです。使いたければソース読んで理解してください。
###Step Up

ここでの設定を、Ruby のクラスの継承機能を使えば継承することができます。

たとえば、BasicConfig という基本的な設定を記述する部分を書いて、その後それを継承して、特殊化（たとえば接続するサーバなどを変更する）することができます。

まぁ、いろいろやってみてください。Ruby の式全部書けるんで、夢膨らみます。 