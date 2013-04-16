[New Relic Application Performance Monitoring (APM)](https://addons.heroku.com/addons/newrelic) is an [add-on](http://addons.heroku.com) for on-demand web application performance management. New Relic APM offers seamless integration with the Heroku platform, enabling immediate and automatic access to New Relic's comprehensive capabilities for monitoring, troubleshooting and tuning web applications.

[New Relic Application Performance Monitoring (APM)](https://addons.heroku.com/addons/newrelic)は、オンデマンド方式のwebアプリケーションパフォーマンス管理用の[アドオン](http://addons.heroku.com)です。New Relic APMは、Herokuのプラットフォームとシームレスな統合を提供し、New Relicのモニタリング、トラブルシューティング、そしてwebアプリケーションのチューニングと言った包括的な機能へ迅速かつ自動的にアクセスすることを可能とします。

Adding New Relic APM to an application provides insight into:
New Relic APMをアプリケーションにアドオンすることで、以下のようなことを観測することが可能です:

* Customer satisfaction, via real-time end user experience monitoring
* Health and availability of your entire application, via application monitoring
* Web server resource data for Windows and Linux, via server monitoring

* カスタマーの満足度　～リアルタイムのエンドユーザーエクスペリエンスモニタリング機能により
* アプリケーション全体の健康状態と可用性の確認　～アプリケーションモニタリング機能により
* WindowsとLinuxのWebサーバーリソースの確認 ～サーバーモニタリング機能により


## Supported languages and frameworks
## サポートされている言語とフレームワーク

New Relic APM is available for Ruby, Java, and Python apps. If you're using Ruby, the add-on will work with any Rack app, including Rails & Sinatra.

New Relic APMは、Ruby、Java、Pythonのアプリで利用可能です。もし、Rubyをお使いでしたら、RailsとSinatraを含めた、どのRackアプリでも動作することでしょう。

## Standard add-on installation
## 標準的なアドオンのインストール方法

To install the add-on, run:
アドオンをインストールするために、以下を実行して下さい:

    :::term
    $ heroku addons:add newrelic:standard

Installing the add-on will automatically point you to the integrated Heroku/New Relic account. The add-on automatically creates a private New Relic account, and configures access for Heroku servers. New Relic APM will begin monitoring application performance, end user experience, and server performance collected after the add-on is installed.

アドオンをインストールすることで、自動的にHeroku/New Relicの統合アカウントへポイントされます。アドオンは、自動的にNew Relicのアカウントを作成し、Herokuサーバーへのアクセスを設定します。New Relic APMは、インストール後に収集されたアプリケーションのパフォーマンス、エンドユーザーエクスペリエンス、サーバーパフォーマンスをモニタリングし始めます。

### Upgrading from an existing New Relic installation
既存のNew Relicをアップグレードする方法

If New Relic APM is already installed, simply install the add-on using the steps above to upgrade.
New Relic APMが既にインストール済みであれば、シンプルに上記のインストール方法を使用することでアップグレードが可能です。

## Ruby configuration
## Rubyの設定

The add-on will not install the plugin or create the configuration file. These steps must be completed manually. This allows flexibility in customizing New Relic settings for your application.
アドオンは、プラグインのインストールを行いませんし、設定ファイルの作成も行いません。これらのステップは手動で設定する必要があります。このことは、アプリケーション向けにNew Relicのセッティングを柔軟にカスタマイズ可能であることを意味しています。

Add the New Relic gem to your `Gemfile`:
New Relicを`Gemfile`へ追加します:

    :::ruby
    gem 'newrelic_rpm'

After adding the gem, `bundle install` and commit your changes to `Gemfile` and `Gemfile.lock`.
gemを追加後、`bundle install`を実行し、`Gemfile`と`Gemfile.lock`への変更をコミットして下さい。

If you are using Unicorn, [follow these instructions](http://newrelic.com/docs/troubleshooting/im-using-unicorn-and-i-dont-see-any-data) to configure Unicorn for New Relic.
Unicornをお使いでしたら、Unicorn用のNew Relic設定を行うために、[これらのインストラクション](http://newrelic.com/docs/troubleshooting/im-using-unicorn-and-i-dont-see-any-data)に従って下さい。

[Download this file](https://raw.github.com/gist/2253296/newrelic.yml) and save it at `config/newrelic.yml`, or use the command below. You can modify this file further if you wish to tweak your New Relic configuration.

[このファイル](https://raw.github.com/gist/2253296/newrelic.yml)をダウンロードし、`config/newrelic.yml`へ保存して下さい。または、下記のコマンドをお使い下さい。New Relicの設定を細かく調整したい場合は、このフィルを修正することで可能となります。

    :::term
    $ curl https://raw.github.com/gist/2253296/newrelic.yml > config/newrelic.yml

### Using New Relic from a Rack app
### RackアプリにおけるNew Relic活用方法

<div class="callout" markdown="1">If you are using New Relic with a standard Rails app, you do not need to follow the steps in this section.</div>

<div class="callout" markdown="1">New Relicを標準的なRailsアプリでご使用でしたら、このセクションのステップに従う必要はありません。</div>

When using New Relic with a non-Rails app, you need to manually install the plugin into your code repo. For example, in a Sinatra app, add the `newrelic` gem to your `Gemfile`, then add the following code to your app:
New RelicをRailsアプリ以外でご使用になられる場合、`newrelic`を`Gemfile`へ追加して下さい。その後で、以下のコードをアプリに追加して下さい。:


    :::ruby
    configure :production do
      require 'newrelic_rpm'
    end

Next, specify your application environment:
次に、アプリケーションの環境を明記して下さい。:

    :::term
    heroku config:add RACK_ENV=production

Finally, commit and push to Heroku:
最後に、コミットし、Herokuへプッシュして下さい。:

    :::term
    $ git commit -m "Added New Relic Plugin"
    $ git push heroku master

### Bamboo configuration
### Bambooの設定

<div class="callout" markdown="1">We do not install the New Relic plugin if we detect "newrelic_rpm" gem in your Gemfile.</div>
<div class="callout" markdown="1">もし、Gemfile内に"newrelic_rpm"を見つけた場合、New Relicのプラグインをインストールすることはありません。</div>


Heroku will automatically configure your Ruby app with the latest New Relic plugin on your next `git push`.  This is the same as running

Herokuは、`git push`実行時、自動的に最新版のNew RelicのプラグインをRuby製のアプリへ適用します。
以下のコマンドを実行するのと同等となります。:

    :::term
    $  script/plugin install git://github.com/newrelic/rpm.git

We autoconfigure your `config/newrelic.yml` file with the proper access keys.
`config/newrelic.yml`のファイルを適切なアクセスキーで自動設定します。

#### Customizing the Bamboo configuration
#### Bambooの設定をカスタマイズする


New Relic allows you customize certain settings by editing your configuration file.  Heroku automatically writes this out, so you can't directly edit the file.  By setting certain configuration variables, you can change how the configuration file is generated.

New Relicは、設定ファイルを編集することで、カスタマイズすることを許可しています。Herokuは、これを自動的に書き出すので、直接、設定ファイルを編集することが出来ません。設定変数をセットすることで、設定ファイルが生成される方法を変更することが可能です。


Currently we support setting a custom apdex score, enabling parameter capture, and customizing the error collector.

現在、Herokuでは、apdex scoreのカスタマイズ設定、パラメータのキャプチャー取得、エラーコレクターのカスタマイズをサポートしています。

    :::term
    $ heroku config:add NEW_RELIC_APDEX=0.4
    $ heroku config:add NEW_RELIC_CAPTURE_PARAMS=TRUE
    $ heroku config:add NEW_RELIC_ERROR_COLLECTOR_ENABLED=false
    $ heroku config:add NEW_RELIC_ERROR_COLLECTOR_CAPTURE_SOURCE=false
    $ heroku config:add NEW_RELIC_ERROR_COLLECTOR_IGNORE_ERRORS=ActionController::RoutingError

## Java configuration
## Javaの設定方法

### Download and unzip New Relic
### New Relicをダウンロードと解凍

Download the [latest Java agent](http://download.newrelic.com/newrelic/java-agent/newrelic-api/). Pick the latest agent version and download the zip file `newrelic_agent*.zip` (where * is the current version number). This zip file contains the New Relic agent jar, default config file, and API jar.

最新版の[Java agent](http://download.newrelic.com/newrelic/java-agent/newrelic-api/)をダウンロードして下さい。最新版をピックアップし、`newrelic_agent*.zip`という名称のzipファイルをダウンロードして下さい。（*は最新バージョンの数字となります。）zipファイルには、New Relicのagent jar、初期設定ファイル、API jarが含まれます。

Unzip into the root of your project. This will create a directory called `newrelic` in your application and add the necessary files.

プロジェクトのルートフォルダへ解凍して下さい。アプリケーション内に`newrelic`という名称のディレクトリが作成されますので、そこに必要なファイルを追加して下さい。

Push these changes to your application:
これらの変更をアプリケーションにプッシュして下さい。:

    :::term
    $ git add newrelic
    $ git commit -m 'add newrelic'
    $ git push heroku master

### Enable the Java agent
### Java agentを使用可能とする

Add the following flag to your JAVA_OPTS config var on Heroku: 
下記のフラグをHeroku上のJAVA_OPTS設定変数に追記して下さい。


`-javaagent:newrelic/newrelic.jar`

You can get the current value of your config var with:

    ::: term
    $ heroku config
    ...
    JAVA_OPTS             => -Xmx384m -Xss512k -XX:+UseCompressedOops
    ...

Copy the value and add the Java agent flag:

    :::term
    $ heroku config:add JAVA_OPTS='-Xmx384m -Xss512k -XX:+UseCompressedOops -javaagent:newrelic/newrelic.jar'
    Adding config vars:
      JAVA_OPTS => -Xmx384m -Xss512...lic/newrelic.jar

## Python configuration

Add one line to your `requirements.txt` in your project's root directory that says `newrelic`. Deploying your app will now install the New Relic agent.

### Initialize

Modify the web entry in your `Procfile` to start with `newrelic-admin run-program`. The following example runs Django with a `run_gunicorn` management command:

    :::python
    web: newrelic-admin run-program python hellodjango/manage.py run_gunicorn -b "0.0.0.0:$PORT" -w 3

See the New Relic [full Python installation instructions](https://newrelic.com/docs/python/python-agent-and-heroku) for more detail, or the New Relic [Python troubleshooting tips](https://newrelic.com/docs/python/new-relic-for-python#troubleshooting) for further information. 