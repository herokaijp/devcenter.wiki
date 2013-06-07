PusherはシンプルなAPIでWebSocketを用いたイベントをブラウザに通知できます。PusherはHerokuのAddonとして簡単にインストール出来ます。以下にそのステップを示します。Addonを用いずに、[sign up](https://app.pusherapp.com/accounts/sign_up)から直接Pusherサービスに登録して組み込むことも可能です。

Rails3アプリにPusherを組み込む例を示します。[Herokuでwebアプリを作る](http://docs.heroku.com/quickstart)のドキュメントを読んで準備が済んでいるものとします。

## Pusehr gemをインストール

gemコマンドで ```pusher``` をインストール。または[Gemfile](http://docs.heroku.com/bundler) に ```gem 'pusher'``` と書いて ```bundle install``` して下さい。

    :::term
    $ gem install pusher
    
## アドオンのインストール

    :::term
    $ heroku addons:add pusher:sandbox
  
## ローカル用の設定

ローカルでの ```development``` 環境で利用するPusherの認証情報を取得します。

<p>
<img src="https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/40-original.jpg" alt="Heroku panel" />
<!-- img src="http://pusher.com/images/heroku/heroku-panel-1.png" alt="Heroku panel" / -->
</p>

<p>
<img src="https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/41-original.jpg" />
<!--img src="http://pusher.com/images/heroku/heroku-panel-2.png" alt="Heroku panel" / -->
</p>

以下の情報を ```config/environments/development.rb``` に書き込んで下さい。

    :::ruby
    require 'pusher'

    Pusher.app_id = 2558
    Pusher.key = 'YOUR_KEY'
    Pusher.secret = 'YOUR_SECRET'

## Heroku用の設定

Herokuにpushする場合は、 ```Gemifile``` に以下のように ```pusher``` gem の記載があるだけで良いです。pusherのアドオンをインストールした時点でHerokuの環境変数に必要な認証情報が設定されています。

    :::ruby
    gem 'pusher'

## 確認

## viewの設定

In one of your templates, you will now need to configure a Pusher connection for your javascript. The following subscribes to a channel called 'test_channel' and listens for the 'greet' event:

JavascriptからPusherにアクセス出来るように、以下のように templateに API keyを設定して下さい。
(訳者注意書き: app/assets/javascripts/pusher_setting.js.erbなどに書いてもherokuでは動作し無いことを確認済です。この例のようにhtmlテンプレートに直接書き込んで下さい。)

    :::html
     <script src="http://js.pusher.com/<%= APP_CONFIG[:current_js_version] %>/pusher.min.js"></script>
     <script type="text/javascript">
     var pusher = new Pusher('<%= Pusher.key %>'); // uses your API KEY
     var channel = pusher.subscribe('test_channel');
     channel.bind('greet', function(data) {
       alert(data.greeting);
     });
     </script>

## イベントのトリガー

Railsコントローラーでクライアントが接続しているチャンネルへ、イベントをトリガーします。この例では ```test_channel``` チャンネルへ ```greet``` イベントを発生させています。

    :::ruby
    Pusher['test_channel'].trigger('greet', {
      :greeting => "Hello there!"
    })
    
Railsコントローラーで以上の記述をしたアクションへアクセスすると、ブラウザに ```Hello there!``` と表示されることでしょう。またPusherの管理画面にも Heroku アプリとして、これらのイベントのログが見れると思います。

## Going further

Pusherの雰囲気はつかめたと思います。
更に情報を得るには、 [Pusher documentation](http://pusher.com/docs) を参照して下さい。

開発において、 [Debugging](http://pusher.com/docs/debugging) のドキュメントが役に立つでしょう。Pusherの管理画面はHerokuの管理画面からアクセス出来ることをお忘れなく。
