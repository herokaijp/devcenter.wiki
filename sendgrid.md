<div class="callout" markdown="1">
Adding this add-on will instantly setup your Rails app to send emails using ActionMailer. Check the [usage instructions below](#usage) if you're not using Rails or if you're using another framework to send emails.
</div>

<div class="callout" markdown="1">
このアドオンを追加することで、ActionMailerを使ってemailを送信する機能をRailsアプリへ即座にセットアップすることが出来ます。Railsを使用していない場合、または、email送信用に別のフレームワークを使用している場合は、[使用に関するインストラクション](#usage)の項を参照して下さい。
</div>


[Sendgrid](http://www.sendgrid.com/) offers a modern, API driven approach to SMTP delivery. Currently there are several offers available for Heroku users: Sendgrid starter, a free alternative for apps sending up to 200 messages a day - and several paid plans, for apps with a high volume of emails.

[Sendgrid](http://www.sendgrid.com/)は、SMTP配信にモダン、かつAPI駆動型のアプローチを提供します。現在、Herokuユーザーには、以下のようなものが提供され、利用可能となっています。:　Sendgridスターター、1日200メッセージ送信上限のフリープラン、相当量のメール数を扱うアプリケーションへの各種有料プラン

Sendgrid free
フリープラン
--------------

To enable free Sendgrid add-on, simply run:
フリープランのSendgridアドオンを使用可能とするには、シンプルに下記のコマンドを実行して下さい。:

    :::term
    $ heroku addons:add sendgrid:starter
    Adding sendgrid:starter to myapp...done.

The basic account allows you to send up to 200 emails per day.
ベーシックなアカウントは、1日に200件までのemailを送信することが可能です。

Paid plans
有料プラン
--------------------

Increasing your outgoing email capability is equally simple. To activate one of the paid Sendgrid add-ons:
emailの送信数を増やす操作は、フリープランと同様にシンプルです。有料プランのSendgridアドオンのいずれかをアクティベートして下さい。:

    :::term
    $ heroku addons:add sendgrid:bronze
    Adding sendgridbronze to myapp...done.

Bronze will bump your limit to 40,000 emails per month. [Other plans](http://addons.heroku.com/sendgrid) with more capacity are also available.

Bronzeプランは、1ヶ月に40,000件までのemail送信を可能としてくれます。より上位の処理能力が必要でしたら、[その他のプラン](http://addons.heroku.com/sendgrid)も利用可能となっています。

## Ruby / Rails

<div class="callout" markdown="1">
SendGrid **requires** you to setup the From: address when sending emails. Without it, their SMTP servers will throw exceptions.
</div>
<div class="callout" markdown="1">
SendGridは、email送信の際、From:アドレスを設定するよう**要求**します。設定しなかった場合、SMTPサーバーが例外を返します。
</div>

If you're not using Rails and ActionMailer, or you are using the Cedar [stack](http://devcenter.heroku.com/articles/stack), you will need to setup your email framework manually; check out examples below.

RailsとActionMailerを使用していない場合、または、Cedarの[スタック](http://devcenter.heroku.com/articles/stack)を使用している場合は、emailのフレームワークを手動でセットアップする必要があります。下記の例を参照して下さい。


If your Rails app is using ActionMailer and running on the Bamboo stack, Heroku will automatically configure your app on `git push` after the add-on is installed.

RailsアプリケーションがActionMailerを使用している場合で、かつBambooのスタック上で動作させている場合、アドオンインストール後、`git push`することで、Heroku側がアプリケーションを自動的に設定します。

### ActionMailer

Note that a plugin to automatically configure ActionMailer for Rails is installed on our Bamboo stack. The following settings are necessary on Cedar, or for non-Rails apps using ActionMailer on Bamboo.

Bambooでは、Railsに対し、ActionMailerを自動設定するプラグインがインストールされますので、注意して下さい。Cedar、または、Bamboo上のRails以外のアプリケーションでは、下記のセッティングが必要となります。


#### config/initializers/mail.rb
--------------------------------

    :::ruby
    ActionMailer::Base.smtp_settings = {
      :address        => 'smtp.sendgrid.net',
      :port           => '587',
      :authentication => :plain,
      :user_name      => ENV['SENDGRID_USERNAME'],
      :password       => ENV['SENDGRID_PASSWORD'],
      :domain         => 'heroku.com'
    }
    ActionMailer::Base.delivery_method ||= :smtp

### Pony

We encourage developers to take a look at [Pony](http://github.com/benprew/pony) for something simpler than ActionMailer, yet more convenient than net/smtp.

我々は、開発者の皆さんに、ActionMailerよりシンプルで、net/smtpよりも便利な[Pony](http://github.com/benprew/pony)に目を通すことを推奨しています。

    :::ruby
    Pony.options = {
      :via => :smtp,
      :via_options => {
        :address => 'smtp.sendgrid.net',
        :port => '587',
        :domain => 'heroku.com',
        :user_name => ENV['SENDGRID_USERNAME'],
        :password => ENV['SENDGRID_PASSWORD'],
        :authentication => :plain,
        :enable_starttls_auto => true
      }
    }

### Mail

    :::ruby
    Mail.defaults do
      delivery_method :smtp, {
        :address => 'smtp.sendgrid.net',
        :port => '587',
        :domain => 'heroku.com',
        :user_name => ENV['SENDGRID_USERNAME'],
        :password => ENV['SENDGRID_PASSWORD'],
        :authentication => :plain,
        :enable_starttls_auto => true
      }
    end

## Node.js

<div class="callout" markdown="1">
The sendgrid npm module is fully tested and verified to work on the Cedar stack.
</div>

<div class="callout" markdown="1">
Sendgridのモジュールは、Cedar上で、完全にテストが完了しており、動作が保証されています。
</div>


SendGrid has a Node.js package that is written and maintained by two
core engineers. The code is open source and available on [Github](http://github.com/sendgrid/sendgrid-nodejs).

SendGridには、2人のコアな開発者がコーディングし、メンテナンスしているNode.jsのパッケージがあります。[コード](http://github.com/sendgrid/sendgrid-nodejs)が、Github上にあり、オープンソースで利用可能となっています。


#### package.json
-----------------

    :::javascript
    {
      "name": "node-sendgrid-example",
      "version": "0.0.1",
      "dependencies": {
        "express": "2.2.0",
        "sendgrid": "0.2.1",
      }
    }

    :::javascript
    var SendGrid = require('sendgrid').SendGrid;
    var sendgrid = new SendGrid(
      process.env.SENDGRID_USERNAME,
      process.env.SENDGRID_PASSWORD
      )
    sendgrid.send({
      to: 'recipient@example.com',
      from: 'sender@example.com',
      subject: 'Hello World',
      text: 'Sending email with NodeJS through SendGrid!'
    });

Full documentation of all the features of SendGrid's Node.js package can
be found on [Github](http://github.com/sendgrid/sendgrid-nodejs)

SendGridのNode.jsパッケージに関するドキュメントは、[Github](http://github.com/sendgrid/sendgrid-nodejs)で参照することが可能です。

### Other frameworks
### その他のフレームワーク

Sendgrid has [a large repository of examples](http://docs.sendgrid.com/documentation/get-started/integrate/) for using Sendgrid across multiple languages and frameworks. If your framework is not listed below, we recommend checking out this page.

Sendgridは、多種多様な言語とフレームワークで使用可能となり、[大量のサンプルとなるリポジトリ](http://docs.sendgrid.com/documentation/get-started/integrate/)が存在します。もし、お使いのフレームワークが下記のリストに無い場合、このページを参照することをお勧めします。

Generally speaking, any email framework supporting SMTP and plain authentication can be used with Sendgrid. Configure your email framework to use the server smtp.sendgrid.net and the appropriate port for your connection method, as follow:

一般的に、SMTPと標準的な認証方式をサポートしているフレームワークであれば、Sendgridを使うことが可能となるでしょう。サーバーにsmtp.sendgrid.netを使うよう、フレームワークを設定して下さい。また、以下のようにコネクションメソッド用に適切なポートを設定して下さい。

* 25 or 587 for TLS/plain connections
* 465 for SSL connections

The SMTP username and password are stored in the ENV vars, as you can see in the examples above. To verify that the variables are set use the `heroku config` command.

SMTPのユーザー名とパスワードは、上記した例のように、ENV変数に格納されます。変数がセットされていることを確認するには、`heroku config`コマンドをお使い下さい。

### Community resources
### コミュニティのリソース

* [Heroku Client Plugin](http://github.com/hone/heroku-sendgrid-stats) - get stats on your sendgrid usage.
* [Heroku用クライアントプラグイン](http://github.com/hone/heroku-sendgrid-stats) - Sendgridの利用状況に関する統計を取る機能です。

