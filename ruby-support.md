[Heroku Cedar stack](cedar)は、Rubyの多種多様なランタイムに渡りRubyアプリケーションを実行することが可能であり、
フレームワークに特化したワークフローをサポートします。

このドキュメントは、Rubyアプリーケーションの承認と実行に関わるCedar stackの一般的な動作について記述しています。
フレームワークに特化したチュートリアルは、こちらを参照して下さい。:

* [Getting Started with Ruby on Heroku/Cedar](ruby)
* [Getting Started with Rails 3.0 on Heroku/Cedar](rails3).

## 一般的なサポート

ディプロイされたRubyアプリケーションの種類を問わず、以下のサポートが提供されます。

### アクティベーション

HerokuのRubyサポートは、rootディレクトリに`Gemfile`を管理しているアプリケーションの場合にのみ適用されます。
たとえ、アプリケーションがGemを一つも使っていなかったとしても、アプリケーションがGemを使っていないことを
記述した空の`Gemfile`を含める必要があります。

以降の項に記述されている個々のアクションは、ディプロイされたアプリケーションのタイプに依存し、
以下のようなルールで決定されます:

* `Gemfile`が存在する場合、Rubyアプリケーションであることを示します。
* `config.ru`が存在する場合、Rackアプリケーションであることを示します。
* `config/environment.rb`が存在する場合、Rails 2のアプリケーションであることを示します。
* `Rails::Application`という文字列を含む`config/application.rb`が存在する場合、
　Rails 3のアプリケーションであることを示します。

### ライブラリ

以下のライブラリがRubyのアプリケーションを管理、実行するためのプラットフォームとして使われます。
他のバージョンを指定することは出来ません。

* Bundler v1.2.0.pre: アプリケーション依存の解決と管理

### 環境変数

以下の環境変数がセットされるでしょう。:

* `GEM_PATH` => "vendor/bundle/1.9.1"
* `LANG` => "en-us"
* `PATH` => "bin:vendor/bundle/1.9.1/bin:/usr/local/bin:/usr/bin:/bin"

`GEM_PATH`は、bundlerのgem vendorディレクトリにセットされます。

### プロセスタイプ

以下の2つのプロセスタイプは、常に利用可能となっています。:

    rake: bundle exec rake
	console: bundle exec irb

### 構築時の挙動

When an application is deployed, the build phase configures the underlying Rack or Rails application to use the provisioned database if a `config` directory exists, and a `RAILS_ENV` or `RACK_ENV` environment variable is present.  Under these conditions, a `database.yml` file will be created .  If a `database.yml` file already exists, it will be replaced.  The `database.yml` file is created as Ruby code that dynamically creates its output by parsing the `DATABASE_URL` environment variable.

仮に、`config`ディレクトリが存在し、`RAILS_ENV`または、`RACK_ENV`の環境変数が存在するのであれば、
アプリケーションのディプロイ時、構築フェーズでは、基となるRackやRailsのアプリケーションが供給されたデータベースを
使うように設定します。これらの状況下では、`database.yml`ファイルが作成されます。
もし、`database.yml`が既に存在するのであれば、置き換えされます。`database.yml`ファイルは、`DATABASE_URL`の環境変数を
パースすることで、動的にアウトプットを作成するRubyコードとしてクリエートされます。


## Ruby versions

Please see our [Ruby Versions](ruby-versions) document for instructions on how to specify your ruby version.

Heroku supports the following Ruby versions:

* `1.9.2`
* `1.9.3`

You will get the latest available patchlevel for each version. If your `Gemfile` does not contain a `ruby` entry, you will get the Cedar stack default of `1.9.2-p290`.

## Ruby applications

Pure Ruby applications, such as headless processes and evented web frameworks like Goliath, are fully supported on Cedar.

### Activation

When a deployed application is recognized as a pure Ruby application, Heroku responds with `-----> Ruby app detected`.

    :::term
    $ git push heroku master
    -----> Ruby app detected

### Add-ons

A shared database add-on is provisioned if the Ruby application has the `pg` gem in the `Gemfile`.  This  populates the `DATABASE_URL` environment var.  

### Process types

No default `web` process type is created if a pure Ruby application is detected.  


## Rack applications

Rack applications behave like Ruby applications, with the following additions.

### Activation

A root-level `config.ru` file specifies the existence of a Rack application. Applications recognized as Rack apps are denoted with a `-----> Ruby/Rack app detected` at deploy-time.

    :::term
    $ git push heroku master
    -----> Ruby/Rack app detected

### Environment

The following additional environment variable will be set:

* `RACK_ENV` => "production"

### Add-ons

A shared database add-on is provisioned if the Rack application has the `pg` gem in the `Gemfile`.  This  populates the `DATABASE_URL` environment variable.

### Process types

A default `web` process type is added.  If the deployed application bundles the `thin` gem, then it's defined as follows:

    web: bundle exec thin start -R config.ru -e $RACK_ENV -p $PORT

Otherwise it's defined as:

	web: bundle exec rackup config.ru -p $PORT

## Rails 2.x applications

### Activation

Applications containing a `config/environment.rb` file will be treated as Rails 2 web apps.  Applications recognized as Rails 2.x apps are denoted with a `-----> Ruby/Rails app detected` at deploy-time.

    :::term
    $ git push heroku master
    -----> Ruby/Rails app detected

### Environment

The following additional environment variable will be set:

* `RAILS_ENV` => "production"
* `RACK_ENV` => "production"

### Add-ons

A shared database add-on will be provisioned. This populates the `DATABASE_URL` environment variable.

### Process types

A default `web` process type is added.  If the deployed application bundles the `thin` gem, then it's defined as follows:

    web: bundle exec thin start -e $RAILS_ENV -p $PORT

Otherwise it's defined as:

	web: bundle exec ruby script/server -p $PORT

Two additional process types are declared:

	worker: bundle exec rake jobs:work
	console: bundle exec script/console

### Other

A single plugin is automatically installed in all applications deployed:  [rails\_log\_stdout](https://github.com/ddollar/rails_log_stdout/blob/master/init.rb).  This plugin ensures that all logs are redirected to `stdout`, enabling [Logplex](logging) to capture events.

## Rails 3.x applications

Support for Rails 3.x apps is just like the support for Rails 2.x apps, with the following changes.

### Activation

Applications with a `config/application.rb` file containing the string `Rails::Application` will be treated as Rails 3.x web apps. Apps recognized as Rails 3.x apps are denoted with a `-----> Ruby/Rails app detected` at deploy-time.  

    :::term
    $ git push heroku master
    -----> Ruby/Rails app detected

### Add-ons

A shared database add-on will be provisioned. This populates the `DATABASE_URL` environment variable.

### Process types

A default `web` process type is added.  If the deployed application bundles the `thin` gem, then it's defined as follows:

    web: bundle exec thin start -R config.ru -e $RACK_ENV -p $PORT

Otherwise it's defined as:

	web: bundle exec rails server -p $PORT

A `console` process type is defined:

    console: bundle exec rails console

### Compile phase

As a final task in the compilation phase, the `assets:precompile` Rake task is executed. This will compile all assets and put them in your public directory. For more information refer to [Rails 3.1+ Asset Pipeline on Heroku Cedar](http://devcenter.heroku.com/articles/rails3x-asset-pipeline-cedar).

### Other

A static assets plugin is automatically installed:  [rails3\_serve\_static\_assets](https://github.com/pedro/rails3_serve_static_assets).  This plugin lets the web process serve static assets.