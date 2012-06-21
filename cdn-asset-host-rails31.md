Webのユーザビリティは、ユーザーインターフェースに限るわけではありません: ユーザビリティの大きな構成要素は、速度です。
Webでは、速度とはページのロード時間のパフォーマンスと読み替えられます。アプリケーションのコードにフォーカスすることは重要で、
ページのロード時間を劇的に改善するためのユーザーインターフェースを作り出す簡単な必勝法がたくさん存在します。

Content Delivery Network (CDN)を使うことは、サイトにある静的アセットの配信を最適化してくれます。
このことは、静的アセットへの全リクエストに対するWeb dynoの負荷を下げ、代わりに、動的コンテンツへの
より多くのリクエストを処理出来るよう、dynoを解放します。

Heroku Cedar上のRails 3.1アプリケーションで、`git push heroku`を実行した場合、
`bundle exec rake assets:precompile`のRakeタスクを使うことで、ディプロイのプロセスの一環として、
アセットがプリコンパイルされます。

この記事では、Rails 3.1のコンパイル済みアセットをCDNへ移行することを一工程で可能とする
[asset_sync](https://github.com/rumblelabs/asset_sync)というgemの使い方をお見せします。

<p class="note" markdown="1">
よりシンプルですが、パフォマーンスが劣る、アプリケーション組み込み型の静的アセットキャッシュに関しては、
[Rack::Cache and memcached in Rails 3.1+](rack-cache-memcached-static-assets-rails31)の記事を参照して下さい。
</p>

インストール方法
------------

`Gemfile`へ下記のgemを追加して下さい。:

    :::ruby
    gem "asset_sync"

インストール:

    :::term
    $ bundle install

設定
-------------

まだお持ちでなければ、[S3 アカウントのサインアップ](http://aws.amazon.com/s3/)を行って下さい。
その後で、[config vars](config-vars)へ証明書の追加を行います。:

    :::term
    $ heroku config:add FOG_PROVIDER=AWS AWS_ACCESS_KEY_ID=xxx AWS_SECRET_ACCESS_KEY=yyy

また、バケット名を選択する必要があります。通常は、アプリ名-assetsのような感じになるでしょう。
バケットがまだ存在していないのであれば、[AWS Management Console](http://aws.amazon.com/console/)へサインインし、
最初にバケットを作っておく必要があります。

    :::term
    $ heroku config:add FOG_DIRECTORY=yourappname-assets

`config/environments/production.rb`内に、`asset_host`を記述して下さい。:

    :::ruby
    config.action_controller.asset_host = "https://#{ENV['FOG_DIRECTORY']}.s3.amazonaws.com"

Railsの[AssetTagHelper](http://api.rubyonrails.org/classes/ActionView/Helpers/AssetTagHelper.html)メソッド
（`image_tag`のような）を使用していることを確認して下さい。
このことは、アプリのアセットが、新しいアセットのホストを参照することを保証します。

デフォルト (United States)以外のS3リージョンをお使いの場合、初期化プログラムの全設定オプションについて書かれた
Github上のドキュメント[asset_sync](https://github.com/rumblelabs/asset_sync)を必ず参照して下さい。

アセットの同期
--------------

`git push heroku master`でアプリをディプロイ後、アセットを同期することが出来ます。
データベースのマイグレーション実行前、実行後のいずれかで、下記の処理を実行して下さい。

    :::term
    $ heroku run rake assets:precompile
    Running rake assets:precompile attached to terminal... up, run.2
    Uploading: assets/application-a552e1db33b8be6a42eedf1261916f3c.js
    Uploading: assets/jquery-8a50feed8d29566738ad005e19fe1c2d.min.js.gz
    Uploading: assets/jquery-ui-7e33882a28fc84ad0e0e47e46cbf901c.min.js.gz
    Uploading: assets/rails-bd9ad5a560b5a3a7be0808c5cd76a798.png
    Uploading: assets/application-a552e1db33b8be6a42eedf1261916f3c.js.gz
    Uploading: assets/jquery-8a50feed8d29566738ad005e19fe1c2d.min.js
    Uploading: assets/application-ccb8034635849c44627859332fda6a01.css
    Uploading: assets/jquery-ui-7e33882a28fc84ad0e0e47e46cbf901c.min.js
    Uploading: assets/application-ccb8034635849c44627859332fda6a01.css.gz
    Uploading: assets/manifest.yml
    Done.

Heroku上でアセットがコンパイルされ、S3のバケットと同期が行われます。

ステージング環境/本番環境
------------------

If you have multiple deploys of your app (most commonly, staging and production) you should set each app to have its own `FOG_DIRECTORY`.  For example:
複数のディプロイ（ほとんどの場合、ステージング環境と本番環境）を行っている場合、それぞれの環境に
自身の`FOG_DIRECTORY`を管理するよう、設定する必要があります。

    $ heroku config:add FOG_DIRECTORY=yourappname-assets --remote production
    $ heroku config:add FOG_DIRECTORY=yourappname-assets-staging --remote staging

[Gitリモートとステージング環境/本番環境のディプロイ](multiple-environments)に関しては、こちらを参照して下さい。

SSL Support
-----------

Conditional asset hosts may be used for sites served with both SSL and non-SSL assets:

    :::ruby
    config.action_controller.asset_host = Proc.new do |source, request|
      method = request.ssl? ? "https" : "http"
      "#{method}://#{ENV['FOG_DIRECTORY']}.s3.amazonaws.com"
    end

CDN Support
-----------
    
Large sites that want to maximize their speed may be using [Cloudfront](http://aws.amazon.com/cloudfront/), so enter your Cloudfront host:

    :::ruby
    config.action_controller.asset_host = "http://yourhost.cloudfront.net"

Local Testing
-------------

You can also sync your assets from your local machine by setting your config values as environment variables.

    :::term
    $ export AWS_ACCESS_KEY_ID=xxx export AWS_SECRET_ACCESS_KEY=yyy
    $ export FOG_DIRECTORY=yourapp-dev-assets

Then compile and sync your assets:

    :::term
    $ bundle exec rake assets:precompile
    Uploading: assets/application-9f98b53212a48cc52bc1db6f3031e546.css
    Uploading: assets/application-9f98b53212a48cc52bc1db6f3031e546.css.gz
    Done.

Booting up your local Rails app should now show all of the assets loading off the remote asset host. (Once you know everything is working you may want to revert your development environment config to not use an external asset host. Otherwise this will require running the compile task after each change to CSS and JavaScript).

Asset References in CSS / JS
----------------------------

If you are using background image references in your *CSS* you will need some additional configuration to ensure those also reference the new asset host. Our approach is to use the new *multiple asset pre-processor* support. 

For example, the file `app/assets/master.css`:

    :::css
    .selector {
      background: url('logo.png');
    }

Would become `app/assets/master.css.erb`:

    :::css
    .selector {
      background: url(<%= asset_path 'logo.png' %>);
    }

Results
-------

Visit your app in your browser.  If you open the **Resources** tab in the Safari or Google Chrome developer you can see that the app is now serving assets from S3.

You can also do some ad-hoc benchmarks to see the difference in speed from our original and new asset host:

    :::term
    $ time curl http://my-domain.org/assets/logo.png > /dev/null

    $ time curl http://my-bucket.s3.amazonaws.com/assets/logo-f3626b3c07a87edb678237aa63edb414.png > /dev/null

Advanced Configuration
----------------------

There are additional features available in asset_sync, not covered in this article.  Read the [full documentation](https://github.com/rumblelabs/asset_sync) to learn about:
	
* Support for Rackspace
* Multi-region support
* Automatic gzip compression
* Flags for keeping or deleting previously compiled files
* Additional configuration options