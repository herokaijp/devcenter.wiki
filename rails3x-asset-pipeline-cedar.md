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
slug compilationのプロセス中の環境では、アプリの変数設定は利用出来ません。`assets:precompile`タスクを実行するために
アプリはロードされている必要があるので、環境変数の存在を必要とするいかなる初期化コードも`nil`ケースを素直にハンドルします。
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
アプリケーション内に実装する方法と、より流行している[CDN](cdn-asset-host-rails31)にて実装する方法があります。
アプリケーションからアセットを配信することは、dynoのリソースを大幅に必要とします。
そのため、ニーズに合わせて適切なアセットのキャッシュに関するストラテジーを立案して下さい。

トラブルシューティング
---------------

### assets:precompileの失敗

There's no fix or workaround at this time if assets:precompile is failing during slug compilation. Below we describe common issues you might run into and the reasons why it isn't working.

The most common cause of failures in `assets:precompile` is an app that relies on having its environment present to boot. Your app's config vars are not present in the environment during slug compilation, so you should take steps to handle the `nil` case for config vars (and add-on resources) in your initializers.

If you see something similar to the following:

    :::term
    could not connect to server: Connection refused
    Is the server running on host "127.0.0.1" and accepting
    TCP/IP connections on port xxxx?

This means that your app is attempting to connect to the database as part of `rake assets:precompile`. Because the config vars are not present in the environment, we use a placeholder `DATABASE_URL` to satisfy Rails. The full command run during slug compilation is:

     env RAILS_ENV=production DATABASE_URL=scheme://user:pass@127.0.0.1/dbname bundle exec rake assets:precompile 2>&1

* `scheme` will be replaced with an appropriate database adapter as detected from your `Gemfile`

While precompiling assets, in Rails 3.1.1 and up, you can prevent initializing your application and connecting to the database by ensuring that the following line is in your `config/application.rb`:

    :::term
    config.assets.initialize_on_precompile = false

If `rake assets:precompile` is still not working, you can debug this locally by configuring a nonexistent database in your local `config/database.yml` and attempting to run `rake assets:precompile`. Ideally you should be able to run this command without connecting to the database.

### therubyracer

If you were previously using `therubyracer` or `therubyracer-heroku`, these gems are no longer required and strongly discouraged as these gems use a very large amount of memory.

### Updating PATH

If you need to compile assets at runtime, you must add `bin` to your PATH to access the JavaScript runtime. Check your current configuration using `heroku config`:

    :::term
    $ heroku config
    PATH => vendor/bundle/ruby/1.9.1/bin:/usr/local/bin:/usr/bin:/bin

If your PATH variable does not include `bin` on its own, update it by running:

    :::term
    $ heroku config:add PATH=bin:vendor/bundle/ruby/1.9.1/bin:/usr/local/bin:/usr/bin:/bin
    Adding config vars:
      PATH => vendor/bundle/ru...usr/bin:/bin:bin
    Restarting app... done, v7.