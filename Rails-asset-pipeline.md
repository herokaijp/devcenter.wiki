HerokuのCedarスタック上で動くRailsアプリケーションはアセットパイプラインをローカルかデプロイ時、もしくは実行時にコンパイルした状態にすることができます。新しいユーザの方ならば、この先を進める前に[Cedar上でRails 3.xのアプリケションを作るためのチュートリアル](/articles/rails3)を読む事をおすすめします。

<div class='callout' markdown="1">環境変数は、コンパイル時には利用可能ではありません。これは、アセットのコンパイル時にこれらが必要になった場合にタスクが適切に実行されない事を意味します。ベストプラクティスとして、アプリケーションをコンパイル時に環境変数を必要としない形に書き換える事です。 もしこれが出来ない場合は, <a href='https://devcenter.heroku.com/articles/labs-user-env-compile'>user-env-compile</a> というラボ機能を使う事が出来ます。しかし、できることなら使用は避けた方が良いでしょう。</div>

## Rails3のアセットパイプライン

RailsのアセットパイプラインはHerokuのCedarスタックでサポートされています。新しいパイプラインは、Railsスタックの中でアセットに１級の市民権を与えました。デフォルトで、RailsはJavaScriptを書くために[CoffeeScript](http://jashkenas.github.com/coffee-script/)を使用し、CSSを書くために[SCSS](http://sass-lang.com/)を使用します。DHHは彼の[Railsカンファレンスでのキーノート](http://www.youtube.com/watch?v=cGdCI2HhfAU)の中で素晴らしいイントロダクションをしてくれました。

Railsのアセットパイプラインはアセットをコンパイルし、毎回アプリが起動するたびにコンパイルされるよりも良い、フロントで常にキャッシュされた状態にしておく`assets:precompile`rakeタスクを提供します。

Herokuでアセットパイプラインを使う方法は３つあります。

1. ローカルでアセットをコンパイルする。
2. Slugを作っているときにアセットをコンパイルする。
3. 実行時にアセットをコンパイルする。

### アセットをローカルでコンパイル

<div class="callout" markdown="1">
`public/assets/manifest.yml`があなたのアプリケーション内にあると、Herokuはあなた自身でアセットのコンパイルを管理すると仮定し、Heroku自身ではアセットをコンパイルしません。
</div>

ローカルであなたのアセットをコンパイルするためには、`assets:precompile`タスクをローカルで、あなたのアプリケーション上で実行してください。プロダクション環境のアセットが生成されるように、`production`環境を使う事を忘れないでください。

    :::term
    RAILS_ENV=production bundle exec rake assets:precompile

`public/assets`ディレクトリが作成されます。このディレクトリの中に、コンパイルされたアセットのmd5sumsが含まれている`manifest.yml`があると思います。`public/assets`をあなたのGitリポジトリにAddする事で、Herokuで利用可能になります。

    :::term
    git add public/assets
    git commit -m "vendor compiled assets"

Pushした時、出力されたメッセージの中に、あなたがローカルでアセットをコンパイルしたことを検知したメッセージがあるはずです : 

    :::term
    -----> Preparing Rails asset pipeline
           Detected manifest.yml, assuming assets were compiled locally

### Slug作成時のアセットのコンパイル

<div class="callout" markdown="1">
アプリケーションの設定変数は、Slugの作成処理中の環境では使う事ができません。なぜならアプリケーションは`assets:precompile`タスクを実行するためにロードされている必要があり、環境変数を要求する初期化コードが`nil`の場合を十分に考慮して制御されなければいけなくなるためです。
</div>

もし、ローカルでアセットのコンパイルがガスんでいない場合、私たちは`assets:precomplie`タスクをSlugの作成中に実行しようとします。あなたのPush時の出力は以下のようになるでしょう : 

    :::term
    -----> Preparing Rails asset pipeline
           Running: rake assets:precompile

私たちのSlugの作成処理にRakeタスクがどのように動くのかという説明がある、下のトラブルシューティングのセクションを確認してください。

### 実行時のアセットのコンパイル

もし、`assets:precompile`タスクが失敗したら、実行時のアセットの収集がうまく行かなくなり、出力がそれを示します。

<div class="callout" markdown="1">
実行時のアセットの収集がうまく動かない場合は、これは最後の手段として使われるべきです。実行時のコンパイルはRailsに対してアセットをDynoの起動時ごとにコンパイルすることを要求し、あたらしいDynoが利用可能になるウェイトタイムを増やすことになります。
</div>

    :::term
    -----> Preparing Rails asset pipeline
           Running: rake assets:precompile
           ERROR: Unable to connect to memcached
           Precompiling assets failed, enabling runtime asset compilation
           Injecting rails31_enable_runtime_asset_compilation

デフォルトでは、Railsはアセットが実行時にコンパイルされることを阻止しようとします。そのため、私たちは実行時のアセットコンパイルを可能にするために、[このプラグイン](https://github.com/hone/rails31_enable_runtime_asset_compilation)を差し込んでいます。

## アセットのキャッシュ

静的なアセットのキャッシュは、アプリケーション内で[Rack::Cache](rack-cache-memcached-static-assets-rails31)ミドルウェアを使うか、[CDN](cdn-asset-host-rails31)を使ってより分散的な状態で実現をすることができます。あなたのアプリケーションからアセットを提供する事は、Dynoのリソースを要求することになるため、あなたのニーズに合った適切なアセットキャッシュの方法を検討してください。

トラブルシューティング
---------------

### assets:precompile の失敗

Slugの作成時にassets:procompileが失敗している場合についての修正や対応は、今回ここにはありません。以下で私たちはなぜ動かないのかという理由について見てみたいと思います。

一番一般的な`assets:precompile`の失敗の原因は、アプリケーションが起動するためにその環境の存在に依存していることにあります。あなたのアプリケーションの設定変数はSlug作成時にその環境に存在していません、そのためあなたは、イニシャライザのなかで設定変数(またアドオン)について`nil`の場合を想定してハンドリングするようにステップをふむ必要があります。

もし、以下のようなものを見た場合、 : 

    :::term
    could not connect to server: Connection refused
    Is the server running on host "127.0.0.1" and accepting
    TCP/IP connections on port xxxx?

これは、あなたのアプリケーションが`rake assets:precompile`の一部として、データベースに接続しようとしているところです。なぜなら、設定変数はその環境内で存在していないにもかかわらず、Railsを特定するために`DATABASE_URL`プレースホルダを使用しているためです。Slugの作成時に実行する完全なコマンドは以下の通りです : 

     env RAILS_ENV=production DATABASE_URL=scheme://user:pass@127.0.0.1/dbname bundle exec rake assets:precompile 2>&1

* `scheme` は`Gemfile`から転出された適切なデータベースのアダプタに置き換えられます。

アセットをプリコンパイルしている間、Rails 3.xでは、`config/applicaiton.rb`の中で以下の行をこの通りにすることでデータベースの接続と、初期化処理をしないようにすることができます。

    :::term
    config.assets.initialize_on_precompile = false

Rails 4.x ではこのオプションは削除され、もう必要ありません。

もし、`rake assets:precomile`がまだ動いているようであれば、存在していないデータベースを`config/database.yml`内で設定し、`rake assets:precompile`を実行しようとすることで、ローカルでこれをデバッグすることができます。理想的にはあなたはデータベースに接続することなしで、このコマンドが実行できるようになっているべきです。

### therubyracer

もし、以前`therubyracer`か`therubyracer-heroku`を使っていた場合は、これらのGemがメモリの大部分を消費するため、もう必要となくなり、強く非推奨となりました。

### PATHの更新

もし、実行時にアセットをコンパイルする必要がある場合、JavaScriptの実行系にアクセスするため、必ずあなたのPATHに`bin`を追加してください。`heroku config`を使って現在のあなたの設定を確認してください : 

    :::term
    $ heroku config
    PATH => vendor/bundle/ruby/1.9.1/bin:/usr/local/bin:/usr/bin:/bin

もし、あなたのPATH変数がそれ自身に`bin`を含んでいない場合は、以下を実行することで更新をしてください : 

    :::term
    $ heroku config:set PATH=bin:vendor/bundle/ruby/1.9.1/bin:/usr/local/bin:/usr/bin:/bin
    Adding config vars:
      PATH => vendor/bundle/ru...usr/bin:/bin:bin
    Restarting app... done, v7.