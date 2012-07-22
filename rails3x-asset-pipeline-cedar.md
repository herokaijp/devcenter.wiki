初めに
------------------

Bamboo stackでは、Rails 3.1と3.2は、アセットパイプライン無しで実行することが可能でありますが、
これらのバージョンのRailsは、HerokuのCedar stack上で実行するのがベストと言えます。
新規ユーザーの方は、これより先に進む前に、Cedar上にRails 3.xのアプリを作成する[チュートリアル](rails3)を
読むことをオススメします。

アセットパイプライン
------------------

Railsの新機能であるアセットパイプラインは、HerokuのCedar stack上でサポートされています。
この新たなパイプラインは、アセットをRailsのスタック内で最優先として扱います。
デフォルトで、RailsはJavaScriptへ[CoffeeScript](http://jashkenas.github.com/coffee-script/)を
CSSへ[SCSS](http://sass-lang.com/)を採用しています。
アセットパイプラインに関しては、DHHが素晴らしい[キーノート](http://www.youtube.com/watch?v=cGdCI2HhfAU)を
RailsConfで行っています。

Railsのアセットパイプラインは、`assets:precompile`のRakeタスクを実行することで提供されます。
このRakeタスクを実行することで、アセットがコンパイルされ、かつアプリが起動する度にコンパイルを実施するのではなく、
その手前でキャッシュされるよう許可されます。

Herokuでは、アセットパイプラインを使うには、３通りの方法があります。

1. アセットをローカルでコンパイルする。
2. slug compilation中にアセットをコンパイルする。
3. ラインタイム中にアセットをコンパイルする。

### アセットをローカルでコンパイルする ###

<div class="callout" markdown="1">
もし、アプリ中に`public/assets/manifest.yml`が検出された場合、Herokuは、アセットのコンパイルを
独自に行おうとしていると判断し、アセットをコンパイルしようとしなくなります。
</div>

アセットをローカルでコンパイルするために、アプリ上で`assets:precompile`タスクを実行して下さい。
本番環境のアセットのバージョンが生成されるようにするために、`production`環境を使用していることを明確にして下さい。

    :::term
    RAILS_ENV=production bundle exec rake assets:precompile

`public/assets`ディレクトリがクリエートされるでしょう。このディレクトリ内に、コンパイルされたアセットの
md5sumsを含んだ`manifest.yml`があります。`public/assets`をGitのリポジトリへ追加することで、Herokuでも
利用可能となります。

    :::term
    git add public/assets
    git commit -m "vendor compiled assets"

プッシュ時、ローカルでコンパイルされたアセットが検出された旨、表示されます。

    :::term
    -----> Preparing Rails asset pipeline
           Detected manifest.yml, assuming assets were compiled locally

### slug compilation中にアセットをコンパイルする ###

<div class="callout" markdown="1">
slug compilationのプロセス中の環境では、アプリの設定変数は利用出来ません。`assets:precompile`タスクを実行するために
アプリはロードされている必要があるので、設定変数の存在を必要とするいかなる初期化コードも`nil`ケースを素直にハンドルします。
</div>

もし、コンパイルされたアセットをローカルで管理していないのであれば、Herokuでは、slug compilation中に
`assets:precompile`のタスクを実行しようと試みます。プッシュの結果は以下のようになるでしょう。:

    :::term
    -----> Preparing Rails asset pipeline
           Running: rake assets:precompile

slug compilationのプロセス中、どのようにRakeタスクが機能するかに関する説明は、
以下にあるトラブルシューティングのセクションを参照して下さい。

### ラインタイム中にアセットをコンパイルする ###

もし、`assets:precompile`タスクが失敗した場合、その結果が画面に表示され、アセットのruntime compilationが
利用可能となります。

<div class="callout" markdown="1">
アセットのruntime compilationが機能するようになるものの、これは最終手段として使われるべきです。
runtime compilationを使うことは、新たなdynoが利用可能となる待ち時間を増やし、dynoが立ち上がる度に、
Railsがアセットをコンパイルすることを必要とします。
</div>

    :::term
    -----> Preparing Rails asset pipeline
           Running: rake assets:precompile
           ERROR: Unable to connect to memcached
           Precompiling assets failed, enabling runtime asset compilation
           Injecting rails31_enable_runtime_asset_compilation

デフォルトで、Railsは、ランタイム中にアセットがコンパイルされることを防ぎます。
そこで、アセットのruntime compilationが使えるよう、
我々は、この[プラグイン](https://github.com/hone/rails31_enable_runtime_asset_compilation)を導入しています。

## アセットのキャッシュ

静的アセットのキャッシュには、[Rack::Cache](rack-cache-memcached-static-assets-rails31)のミドルウェアを使い
アプリケーション内に実装する方法と、より普及している[CDN](cdn-asset-host-rails31)にて実装する方法があります。
アプリケーションからアセットを配信することは、dynoのリソースを大幅に必要とします。
そのため、ニーズに合わせて適切なアセットのキャッシュに関するストラテジーを立案して下さい。

トラブルシューティング
---------------

### assets:precompileの失敗

slug compilation中にassets:precompileが失敗する場合、現在のところ、これに対する修正や回避策はありません。
以下に、今後出くわすであろう共通の問題と機能しない理由について記述して行きます。

`assets:precompile`の失敗における最も共通の原因は、起動するのに環境を現在形にすることに頼っているアプリ側にあります。
slug compilation中はアプリの設定変数は環境内に存在しないので、イニシャライザの設定変数（それとアドオンのリソース）に対し
`nil`ケースをハンドルするために、段階を踏む必要があります。

以下の文言と似たものを見るかもしれません。:

    :::term
    could not connect to server: Connection refused
    Is the server running on host "127.0.0.1" and accepting
    TCP/IP connections on port xxxx?

これは、アプリが`rake assets:precompile`の一環として、データベースへ接続しようと試みていることを意味しています。
設定変数が環境内に存在しないことから、我々はRailsが満足するよう、`DATABASE_URL`を代替として使います。
slug compilation中に実行されるフルコマンドは次の通りです。:

     env RAILS_ENV=production DATABASE_URL=scheme://user:pass@127.0.0.1/dbname bundle exec rake assets:precompile 2>&1

* `scheme`の箇所は、`Gemfile`から検出された適切なデータベースアダプターに置き換えられるでしょう。

アセットをプリコンパイルする一方、Rails 3.1.1またはそれ以上のバージョンでは、`config/application.rb`内に
以下の行を記すことにより、アプリケーションがイニシャライズされることと、データベースへ接続することを防ぐことが出来ます。:

    :::term
    config.assets.initialize_on_precompile = false

もし、これでも`rake assets:precompile`が機能しないのであれば、ローカルの`config/database.yml`内に
存在しないデータベースを設定し、`rake assets:precompile`を実行しようと試みることで、デバッグが可能となります。
理想的には、データベースへ接続せずに、このコマンドを走らせることが可能となるべきでしょうが。

### therubyracer

もし、以前`therubyracer`や`therubyracer-heroku`を使用していたのであれば、これらのGemは非常に大きなメモリを使うので、
もはや必要とされず、使用しないことを強く推奨します。

### PATHの更新

もし、ランタイムでアセットをコンパイルする必要があるのであれば、JavaScriptのランタイムにアクセスするために、
PATHへ`bin`を追加する必要があります。
`heroku config`を使い、現在の設定を確認して下さい。:

    :::term
    $ heroku config
    PATH => vendor/bundle/ruby/1.9.1/bin:/usr/local/bin:/usr/bin:/bin

もし、PATH変数が`bin`を含んでいないのであれば、以下を実行することで更新して下さい。:

    :::term
    $ heroku config:add PATH=bin:vendor/bundle/ruby/1.9.1/bin:/usr/local/bin:/usr/bin:/bin
    Adding config vars:
      PATH => vendor/bundle/ru...usr/bin:/bin:bin
    Restarting app... done, v7.