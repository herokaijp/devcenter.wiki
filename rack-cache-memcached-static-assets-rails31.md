<p class="callout" markdown="1">
少し複雑になりますけど、静的アセットを供給するためには、CDNを使用することが最も効率的なオプションとなります。
詳細はこちらの記事を参照して下さい。 <a href="cdn-asset-host-rails31">CDN asset host</a>
</p>

Ruby on Railsのアプリケーションでは、[Cedar stack](cedar)上にアセットを効率的に供給するために
[Rack::Cache](http://rtomayko.github.com/rack-cache/)を使うべきです。
適切なRack::Cacheの使用は、レスポンスタイムを改善し、ロードを減らし、アプリケーションを通して静的アセットを
供給する際に重要となります。

この記事は、Rack::Cacheを使ったキャッシュのアセットの概念についてサマライズしています。
また、Rails 3.1のアプリケーションとアセットパイプラインの適切な設定に関しても、手順を示します。

<p class="note" markdown="1">
この記事で<a href="https://github.com/heroku/rack-cache-demo">参照するアプリケーション</a>のサンプルコードは、
GitHub上に置かれており、
<a href="http://rack-cache-demo.herokuapp.com/">http://rack-cache-demo.herokuapp.com/</a>で
動作を確認することが出来ます。
</p>

## Rackを理解する

Rack::Cacheは、[Rack](http://rack.rubyforge.org/doc/)のミドルウェアで、アプリケーションに対し、HTTPのキャッシュを
可能とし、メインのRailsアプリケーションからワークを獲得すること無しに、バックエンドのストレージからアセットを供給することを
アプリケーションに対し許可します。

ミドルウェアと呼ばれる、リクエストを得て、それをステップの連続でパスすることにより、Rackは高いレベルで動作します。
それぞれのRackミドルウェアは、いくつかのアクションを実行し、それからRack内の次のミドルウェアへリクエストをパスします。
最終的にはリクエストは適切にフォーマットされ、アプリケーションに返されます。

Rackは、計量かつ柔軟に記述されます。もしミドルウェアが、直接、リクエストに対しレスポンス出来るのであれば、
Railsアプリケーションへアクセスする必要はありません。これは、リクエストがより早く返され、Railsアプリケーションの
全体のロードを減らすことを意味します。

## Rack::Cache のストレージ

Rack::Cacheは、２つの異なるストレージ領域を持っています。: metaとentityのストアです。
metaストアは、HTTPリクエストとレスポンスヘッダを含む、それぞれのキャッシュに関する高度なレベルの情報を格納します。
この領域は、高頻度でアクセスされる小さな塊のデータを格納します。
entityストアは、metaストアよりはアクセス頻度が下がるものの、比較的大きめのデータ量となるbodyの中身を格納します。

Rack::Cacheは、３つの異なるストレージエンジンを提供します。: `file`、`heap`、`memcache`です。
`file`エンジンの格納データは、低速なものの、メモリ効率は良いです。
`heap`エンジンを使うことは、プロセスメモリをより高速に使えるものの、無制限にプロセスメモリが増え続けるのであれば、
パフォーマンスに大きな影響を与えます。
`memcache`エンジンを使うことは、多数のオブジェクトを格納するには適さないものの、最も高速な手段となります。

<div class="callout" markdown="1">
entityストアとmetaストアに関する情報は、こちらを参照して下さい。
<a href="http://rtomayko.github.com/rack-cache/storage">Rack Cache Storage</a>
</div>

`memcache`エンジンでmetaストアを使うことは、共有されるmetaデータへ高速なアクセスが可能となることを意味します。
`file`エンジンでentityストアとより多くのオブジェクトを扱うという選択肢もあるものの、
効率的で予測可能なパフォーマンスを発揮し、Herokuでは推奨されています。

## Memcacheをローカルへインストール

<div class="callout" markdown="1">
その他OSへのインストール方法は、こちらで見つけることが出来ます。
<a href="http://devcenter.heroku.com/articles/memcache">Memcache add-on article</a>
</div>

アプリケーションをローカルで実行し、Rack::Cacheをテストするために、Memcacheをインストールする必要があります。
Mac OSXでは、homebrewのようなツールを使用することで、インストール可能です。

    :::term
    $ brew install memcached

homebrewでのインストールの最後に、システム起動時にMemcacheをマニュアルでスタートさせるか、自動でスタートさせるかの
インストラクションが表示されます。

## Railsのキャッシュストアの設定

Herokuでは、Memcacheと一緒に、`Rack::Cache`のバックエンドとして
[Dalli](https://github.com/mperham/dalli)というgemを使用することを推奨しています。
`Gemfile`へ下記を追加して下さい。:

    :::ruby
    gem 'dalli'

Dalliのアプリケーション依存関係を確立するために`bundle install`を実行した後、
`config/application.rb`内の下記を修正することで、RailsへDalliをキャッシュストアとして使うことを伝えます。

    :::ruby
    config.cache_store = :dalli_store

ローカルのRailsコンソールを起動し、シンプルなKey-Valueのセット/ゲットをすることで、
Dalli/Memcacheの設定を確定して下さい。

    :::term
    $ rails c
    > memcache = Dalli::Client.new
    > memcache.set('foo', 'bar')
    > memcache.get('foo')
    'bar'

Memcacheを使うためのアプリケーション設定が完了しますと、次は、Rack::Cacheを設定することとなります。

## Rack::Cacheの設定

ビルトインされたRailsのRack::Cacheへ、適切なストレージのバックエンドを明示するため、
`config/environments/production.rb`の環境設定ファイルを修正して下さい。

    :::ruby
    config.action_dispatch.rack_cache = {
      :metastore    => Dalli::Client.new,
      :entitystore  => 'file:tmp/cache/rack/body',
      :allow_reload => false
    }

<p class="note" markdown="1">
仮に明示しなかった場合、`Dalli::Client.new`は自動的に`MEMCACHE_SERVERS`環境変数からMemcacheサーバの場所を
検索します。環境変数から取得出来なければ、localhostと初期ポートをデフォルトとします。
</p>

## 静的アセットの供給

<div class="callout" markdown="1">
`production.rb`のコンフィグに関しては、GitHub上のものを参照して下さい。
<a href="https://github.com/heroku/rack-cache-demo/blob/master/config/environments/production.rb">reference application</a>
</div>

To allow your application to properly serve, invalidate and refresh static assets several config settings must be updated in `config/environments/production.rb`. Allow Rails to serve assets with the `serve_static_assets` setting.

アプリケーションが適切に、静的アセットを供給、無効、リフレッシュ出来るように、`config/environments/production.rb`内の
いくつかのコンフィグを更新する必要があります。`serve_static_assets`のセッティングを行うことで、
Railsが静的アセットを供給出来るよう許可して下さい。

    :::ruby
    config.serve_static_assets = true

Additionally, specify how long an item should stay cached by setting the Cache-Control headers. Without a Cache-Control header static files will not be stored by `Rack::Cache`

    :::ruby
    config.static_cache_control = "public, max-age=2592000"

These settings tell `Rack::Cache` to store static elements for a very long time. To properly invalidate modified files Rails updates a hash digest in the file name. Enable this approach with the `config.assets.digest` setting.

    :::ruby
    config.assets.digest = true

You also want to confirm that caching is turned on in production.

    :::ruby
    config.action_controller.perform_caching = true

## Provision Memcache add-on

Since you will use memcache as your `Rack::Cache` metastore, you will need to add the [Memcache add-on](https://addons.heroku.com/memcache) to your application on Heroku.

    :::term
    $ heroku addons:add memcache
    ----> Adding memcache to myapp... done, v25 (free)

## Caching in production

Deploy the application to Heroku and use the `heroku logs` command to view cache output.

    :::term
    $ git push heroku master
    $ heroku logs --ps web -t

<div class="callout" markdown="1">
Using a hard refresh clears your browser cache and is useful for forcing asset requests.
</div>

You should see `cache` entries in your production log-stream. Tailing `miss, store` tokens indicate that the item was not found in the cache but has been saved for the next request.

    :::term
    cache: [GET /assets/application-95bd4fe1de99c1cd91ec8e6f348a44bd.css] miss, store
    cache: [GET /assets/application-95fca227f3857c8ac9e7ba4ffed80386.js] miss, store
    cache: [GET /assets/rails-782b548cc1ba7f898cdad2d9eb8420d2.png] miss, store

`fresh` indicates item was found in cache and will be served from cache.

    :::term
    cache: [GET /assets/application-95bd4fe1de99c1cd91ec8e6f348a44bd.css] fresh
    cache: [GET /assets/application-95fca227f3857c8ac9e7ba4ffed80386.js] fresh
    cache: [GET /assets/rails-782b548cc1ba7f898cdad2d9eb8420d2.png] fresh

Your Rails 3.1+ application is now configured to cache static assets using Memcached, freeing up dynos to perform dynamic application requests.

## Debugging

If a setting is not configured properly, you might see `miss` in your logs instead of `store` or `fresh`.

    :::term
    cache: [GET /assets/application-95bd4fe1de99c1cd91ec8e6f348a44bd.css] miss
    cache: [GET /assets/application-95fca227f3857c8ac9e7ba4ffed80386.js] miss
    cache: [GET /assets/rails-782b548cc1ba7f898cdad2d9eb8420d2.png] miss

When this happens ensure that the Cache-Control header exists by using `curl` to inspect asset response headers.

    :::term
    $ curl -I 'http://rack-cache-demo.herokuapp.com/assets/shipit-72351bb81da0eca408d9bd8342f1b972.jpg'
    HTTP/1.1 200 OK
    Age: 632
    Cache-Control: public, max-age=2592000
    Content-length: 70522
    Etag: "72351bb81da0eca408d9bd8342f1b972"
    Last-Modified: Sun, 25 Mar 2012 01:51:21 GMT
    X-Rack-Cache: fresh

The response headers should contain `Cache-Control` with the value specific in the `config.static_cache_control` setting i.e.: `public, max-age=2592000`. Also confirm that you are seeing the `X-Rack-Cache` header indicating the status of your asset (fresh/store/miss). If you see unexpected results please check your production configuration settings. 


### Rack server environment on thin

When using the thin web server, ensure that `Rack::Cache` settings are properly configured, by passing `$RACK_ENV` at start time in your [Procfile](https://devcenter.heroku.com/articles/procfile).
    
    web: bundle exec rails server thin -p $PORT -e $RACK_ENV



### Inconsistent file versions

If you modify a file and your server continues to serve the old file check that you committed it to your Git repository before deploying. You can check to see if it exists in your compiled code by using `heroku run bash` and listing the contents of the `public/assets` directory. This directory should contain the hashed asset file names.

    :::term
    $ heroku run bash
    Running bash attached to terminal... up, run.1
    $ ls public/assets
    application-95bd4fe1de99c1cd91ec8e6f348a44bd.css      application.css           manifest.yml
    application-95bd4fe1de99c1cd91ec8e6f348a44bd.css.gz   application.css.gz        rails-782b548cc1ba7f898cdad2d9eb8420d2.png
    application-95fca227f3857c8ac9e7ba4ffed80386.js       application.js            rails.png
    application-95fca227f3857c8ac9e7ba4ffed80386.js.gz    application.js.gz

Also confirm that the file is listed in Rails' `manifest.yml`.

    :::term
    $ cat public/assets/manifest.yml
    rails.png: rails-782b548cc1ba7f898cdad2d9eb8420d2.png
    application.js: application-95fca227f3857c8ac9e7ba4ffed80386.js
    application.css: application-95bd4fe1de99c1cd91ec8e6f348a44bd.css

If the file you're looking for does not show up try running `bundle exec rake assets:precompile RAILS_ENV=production` locally and ensure that it is in your own `public/assets` directory.