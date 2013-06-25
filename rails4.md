This article covers how to run a Ruby on Rails application on Heroku. It assumes a knowledge of both Heroku and with Rails. If you are new to either please see the [Rails4 quickstart guide](https://devcenter.heroku.com/articles/rails4-getting-started) instead. This article assumes that you have a copy of the [Heroku toolbelt](https://toolbelt.heroku.com/) installed locally.

この記事は、Heroku上でRuby on Railsのアプリケーションをどのように実行するかについて取り上げています。HerokuとRailsの両方の知識があることを前提としています。もし、どちらか1つでも知識をお持ちで無い場合は、[Rails4のクイックスタートガイド](https://devcenter.heroku.com/articles/rails4-getting-started) を代わりに参照して下さい。また、この記事は、ローカル環境に[Heroku toolbelt](https://toolbelt.heroku.com/)がインストール済みであることを前提としています。


Most of Rails works out of the box with Heroku, however there are a few things you can do to get the most out of the platform. To do this you will need to configure your Rails4 app to connect to Postgres, your logs need to be configured to point to STDOUT, and your application needs to have serving assets enabled in production.

Railsのほとんどの機能は、Heroku上で動作しますが、
これを行うには、Rails4のアプリをPostgresへ接続するように設定したり、ログがSTDOUTへ向くよう設定したり、本番環境でアセットが利用可能となるようアプリケーションを設定する必要があります。

## Logging and assets
## ログとアセット

Heroku [treats logs as streams](http://12factor.net/logs) and requires your logs to be sent to STDOUT. To enable STDOUT logging in Rails4 you can add the `rails_12factor` gem. This gem will also configure your app to serve assets in production. To add this gem add this to your Gemfile:

Herokuでは、[ログをストリームとして扱い](http://12factor.net/logs)、ログがSTDOUTに送られるようにする必要があります。Rails4で、STDOUTのログ機能を有効にするには、`rails_12factor`のgemを追加する必要があります。また、このgemは本番環境へアセットを提供するようアプリの設定を行います。このgemを追加するには、Gemfileへ以下を追記して下さい。:

```
gem 'rails_12factor', group: :production
```

This gem allows you to bring your application closer to being a [12factor](http://12factor.net) application. You can get more information about how the gem configures logging and assets read the [rails_12factor README](https://github.com/heroku/rails_12factor). If this gem is not present in your application, you will receive a warning while deploying, and your assets and logs will not be functional.

このgemは、[12factor](http://12factor.net)にあるようなアプリケーションへ近付けてくれます。このgemが、どのようにログやアセットを設定するかについて、より詳しく知りたい場合は、[rails_12factor README](https://github.com/heroku/rails_12factor)をお読み下さい。このgemが、アプリケーションに存在していない場合、デプロイ時に警告メッセージを受けます。また、アセットとログは機能しない状態となります。


## Postgres

Your application needs to be configured to use the Postgres database. Newly generated Rails4 applications are configured to use [sqlite](https://devcenter.heroku.com/articles/sqlite3). To use Postgres instead add the `pg` gem to your Gemfile:

アプリケーションは、Postgresのデータベースを使用するよう設定される必要があります。新規作成されたRails4のアプリケーションは、[sqlite](https://devcenter.heroku.com/articles/sqlite3)を使用するように設定されます。Postgresを代わりに使用するには、Gemfileへ`pg`gemを追記して下さい。:

```
gem 'pg'
```

We recommend using the same database in development and production to maintain [dev/prod parity](http://www.12factor.net/dev-prod-parity). You will need to remove the `sqlite` gem from your gemfile or place it in a non production group. You can read more about [why you should not run sqlite on Heroku](https://devcenter.heroku.com/articles/sqlite3), which also contains detailed instructions on setting up Postgres locally.

我々は、開発環境と本番環境のどちらにも同じデータベースを使用することを推奨しています。これは、[開発環境と本番環境の同等性](http://www.12factor.net/dev-prod-parity)を保つべきという思想によります。Gemfileから、`sqlite`のgemを削除するか、本番環境以外のグループへ記述を移動して下さい。Herokuでsqliteを使うべきではない理由に関しては、[こちら](https://devcenter.heroku.com/articles/sqlite3)をお読み下さい。この記事では、Postgresをローカル環境に設定する方法についてもより詳細に記載されています。

## Ruby version
## Rubyのバージョン

Rails 4 Requires a Ruby version of 1.9.3 or higher. Heroku has 2.0.0 installed by default for all new applications, so you don't need to do anything here. However, we recommend setting your Ruby version in your Gemfile:

Rails4は、1.9.3以降のバージョンのRubyを必要とします。Herokuでは、新たにアプリケーションを作成するとデフォルトで、2.0.0がインストールされます。そのため、ここでは特別何かをする必要はありません。ですが、Gemfileへお使いのRubyバージョンを記述することを推奨します。:

```
ruby '2.0.0'
```

When you declare your Ruby version, you get parity between production, and between developers.
Rubyのバージョンを宣言することで、製品間、開発者間での環境の違いを無くすことが可能です。

## Upgrading a Rails3 app
## Rails3アプリのアップグレード


If you are upgrading an application from Rails3 you will need to first get your application working with Rails4 locally. We recommend following this [guide for upgrading to Rails4](http://railscasts.com/episodes/415-upgrading-to-rails-4). Once complete, follow the previous instructions. Then you need to run a command to generate a `bin` directory in your project. In the root directory of an app upgraded to Rails for run:

アプリケーションをRails3からアップグレードする場合、まずは、ローカルのRails4環境でアプリケーションが動作するようにする必要があります。我々は、[Rails4へのアップグレードガイド](http://railscasts.com/episodes/415-upgrading-to-rails-4)に従うことを推奨しています。



```
$ rake rails:update:bin
```

This will generate a `bin` directory in the root of your application. Make sure that it is not in your `.gitignore` file, and check this directory and its contents into git. We recommend making large changes in feature branches and testing regularly using staging servers. You can make a new staging server by [forking an existing application](https://devcenter.heroku.com/articles/fork-app) to create a staging application if you do not have a staging server.



## Deploying
## デプロイ

Deploying a Rails4 application is identical to deploying an Rails3 application. Make sure all of your files are in git:

Rails4のアプリケーションをデプロイする方法は、Rails3のデプロイと同じです。全てのファイルがgit内に存在していることを確認して下さい。:


```
$ git add .
$ git commit -m 'deploying rails 4'
```

Then create a new Heroku app by running `$ heroku create`, or push to an existing one by running:
`$ heroku create`を実行し、新規のHerokuアプリを作成するか、または、以下のように既存のアプリへプッシュして下さい。:

```
$ git push heroku master
```

If the deploy fails check the build output for warnings and errors. If it succeeds, but your site does not load correctly, check the logs:
もし、デプロイに失敗するようでしたら、警告とエラーのアウトプットを確認して下さい。デプロイが成功したものの、サイトが正常にロードされない場合は、以下のようにログを確認して下さい。:

```
$ heroku logs --tail
```

## Running

A Rails4 application will be run the same way as a Rails3 application. You can manually define how to start your web process by creating a `Procfile` in the root of your directory:

Rails4のアプリケーションは、Rails3のアプリケーションと同じ方法で実行されます。ルートディレクトリに`Procfile`を生成することで、以下のように、手動でwebプロセスを起動する方法の定義が可能です。:

```
web: bundle exec unicorn -p $PORT -c ./config/unicorn.rb
```

The `PORT` will be assigned to each of your dynos separately through the `PORT` environment variable. Heroku recomends running your Rails4 app on a [concurrent webserver such as Unicorn](https://devcenter.heroku.com/articles/rails-unicorn). If you do not specify a Procfile, Heroku will run your application using the either thin if it is in your gemfile or with webrick through the `$ rails server` command. While webrick is available through the standard library, we do not recommend using in production. To get the best performance and most consistent experience we recommend you specify how to run your web service in your Procfile.

`PORT`環境変数により、`PORT`はそれぞれのdynoに別々で割り当てられます。Herokuは、Rails4のアプリが[Unicornのような並行webサーバー](https://devcenter.heroku.com/articles/rails-unicorn)で実行されることを推奨しています。Procfileに明示しないのであれば、Herokuは、Gemfile内に記述がある場合、thinを使い、`$ rails server`コマンド実行時は、webrickを使用します。webrickは、標準ライブラリで利用可能ですが、本番環境での使用は推奨しておりません。ベストパフォーマンスを得て、一貫性を保つためにも、ご自身のwebサービスがどのように実行されるかをProcfile内に明示することを推奨します。



