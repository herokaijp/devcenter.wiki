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
* `Rails::Application`という文字列を含む`config/application.rb`が存在する場合、Rails 3のアプリケーションであることを示します。

### ライブラリ

以下のライブラリがRubyのアプリケーションを管理、実行するためのプラットフォームとして使われます。
他のバージョンを指定することは出来ません。

* Bundler v1.2.0.pre: アプリケーション依存の解決と管理

### 環境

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

アプリケーションのディプロイ時、仮に、`config`ディレクトリが存在し、`RAILS_ENV`または、`RACK_ENV`の環境変数が
設定されているのであれば、供給されたデータベースを使うよう、構築フェーズでは、基礎的なRackやRailsアプリケーションを設定します。
これらの状況下では、`database.yml`ファイルが作成されます。
もし、`database.yml`が既に存在するのであれば、置き換えされます。`database.yml`ファイルは、`DATABASE_URL`の環境変数を
パースすることで、動的にアウトプットを作成するRubyコードとして生成されます。

## Rubyのバージョン

Rubyのバージョンを明示する方法についてのインストラクションは、[Ruby Versions](ruby-versions)のドキュメントを参照して下さい。

Herokuでは、以下のRubyのバージョンをサポートしています。:

* `1.9.2`
* `1.9.3`

それぞれのバージョンにおける最新の利用可能なパッチレベルが取得されます。もし、`Gemfile`に`ruby`のエントリが含まれていない
のであれば、Cedar stackのデフォルトである`1.9.2-p290`が取得されます。

## Rubyアプリケーション

ヘッドレスプロセスでかつ、イベント駆動型のフレームワークであるGoliathのような、ピュアRubyアプリケーションが
Cedarでは完全にサポートされています。

### アクティベーション

ディプロイされたアプリケーションが、ピュアRubyアプリケーションであると認識された場合、
Herokuは、`-----> Ruby app detected`を返します。

    :::term
    $ git push heroku master
    -----> Ruby app detected

### アドオン

Rubyアプリケーションが、`Gemfile`内に`pg`のGemを管理していた場合、シェアードデータベースのアドオンが供給されます。
これは、`DATABASE_URL`の環境変数に格納されます。

### プロセスタイプ

ピュアRubyのアプリケーションが検知された場合、デフォルトの`web`プロセスタイプが生成されることはありません。

## Rackアプリケーション

Rackアプリケーションは、以下に記載する通り、Rubyアプリケーションのように動作します。

### アクティベーション

rootレベルの`config.ru`ファイルは、Rackアプリケーションの存在を明確にします。
Rackアプリであると認識されたアプリケーションは、ディプロイ時に、`-----> Ruby/Rack app detected`と明示されます。

    :::term
    $ git push heroku master
    -----> Ruby/Rack app detected

### 環境

以下の環境変数が追加でセットされます。:

* `RACK_ENV` => "production"

### アドオン

Rackアプリケーションが、`Gemfile`内に`pg`のGemを管理していた場合、シェアードデータベースのアドオンが供給されます。
これは、`DATABASE_URL`の環境変数に格納されます。

### プロセスタイプ

デフォルトの`web`プロセスタイプが追加されます。もし、ディプロイされたアプリケーションが`thin`のGemをバンドルしているのであれば、
以下のように定義されます。:

    web: bundle exec thin start -R config.ru -e $RACK_ENV -p $PORT

もしくは次のように定義されます。:

    web: bundle exec rackup config.ru -p $PORT

## Rails 2.x アプリケーション

### アクティベーション

`config/environment.rb`ファイルを含むアプリケーションは、Rails 2のwebアプリとして扱われます。
Rails 2.xのアプリとして認識されたアプリケーションは、ディプロイ時に、`-----> Ruby/Rails app detected`と明示されます。

    :::term
    $ git push heroku master
    -----> Ruby/Rails app detected

### 環境

以下の環境変数が追加でセットされます。:

* `RAILS_ENV` => "production"
* `RACK_ENV` => "production"

### アドオン

シェアードデータベースのアドオンが供給されます。これは、`DATABASE_URL`の環境変数に格納されます。

### プロセスタイプ

デフォルトの`web`プロセスタイプが追加されます。もし、ディプロイされたアプリケーションが`thin`のGemをバンドルしているのであれば、
以下のように定義されます。:

    web: bundle exec thin start -e $RAILS_ENV -p $PORT

もしくは次のように定義されます。:

    web: bundle exec ruby script/server -p $PORT

追加で2つのプロセスタイプが宣言されます。:

	worker: bundle exec rake jobs:work
	console: bundle exec script/console

### その他

ある一つのプラグインがディプロイされたアプリケーション全てにインストールされます。:
[rails\_log\_stdout](https://github.com/ddollar/rails_log_stdout/blob/master/init.rb)です。
このプラグインは、[Logplex](logging)がイベントをキャプチャすることを可能とし、
全てのログが`stdout`にリダイレクトされることを保証します。

## Rails 3.x アプリケーション

Rails 3.xのアプリへのサポートは、Rails 2.xのアプリへのサポートと良く似ています。
以下の違いがあるだけです。

### アクティベーション

`config/application.rb`ファイル内に、`Rails::Application`という文字列を含むアプリケーションは、
Rails 3.xのwebアプリとして扱われます。Rails 3.x系として認識されたアプリは、
ディプロイ時に、`-----> Ruby/Rails app detected`と明示されます。

    :::term
    $ git push heroku master
    -----> Ruby/Rails app detected

### アドオン

シェアードデータベースのアドオンが供給されます。これは、`DATABASE_URL`の環境変数に格納されます。

### プロセスタイプ

デフォルトの`web`プロセスタイプが追加されます。もし、ディプロイされたアプリケーションが`thin`のGemをバンドルしているのであれば、
以下のように定義されます。:

    web: bundle exec thin start -R config.ru -e $RACK_ENV -p $PORT

もしくは次のように定義されます。:

    web: bundle exec rails server -p $PORT

`console`のプロセスタイプが定義されます。:

    console: bundle exec rails console

### コンパイルのフェーズ

コンパイルフェーズの最終タスクとして、`assets:precompile`のRakeタスクが実行されます。
これは、全てのアセットをコンパイルし、publicディレクトリへ格納します。
より詳細な情報は、こちらを参照して下さい。
[Rails 3.1+ Asset Pipeline on Heroku Cedar](rails3x-asset-pipeline-cedar)

### その他

静的アセットのプラグインが自動的にインストールされます。:
[rails3\_serve\_static\_assets](https://github.com/pedro/rails3_serve_static_assets)です。
このプラグインは、webプロセスが静的アセットを供給するようにさせます。
