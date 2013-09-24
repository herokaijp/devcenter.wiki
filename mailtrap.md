mailtrap
[Mailtrap](http://mailtrap.io)は安全にE-mailをテスト配信するための[アドオン](http://addons.heroku.com)です。

Mailtrapは **開発環境** や **ステージング環境** から検証目的でメール送信した際にメールの内容を確認できるダミーのSMTPサーバーです。



<p><img src="https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/90-typus_preview.jpg" alt="mock SMTP server" title="mock SMTP server" /> </p>

## アドオンの利用方法

MailtrapアドオンはCLI経由でherokuアプリケーションに追加できます。

    :::term
    $ heroku addons:add mailtrap
    -----> Adding mailtrap to sharp-mountain-4005... done, v18 (free)

SMTPの設定値や認証情報は、`MAILTRAP_HOST`, `MAILTRAP_PORT`, `MAILTRAP_USER_NAME`, `MAILTRAP_PASSWORD` と言った環境変数を通して利用できます。各値の確認は以下のように行います。

    :::term
    $ heroku config -s | grep MAILTRAP
    MAILTRAP_HOST=mailtrap.io
    MAILTRAP_PORT=2525
    MAILTRAP_USER_NAME=user
    MAILTRAP_PASSWORD=pass

Mailtrapアドオンをアプリケーションへインストールした後は、アプリからアドオンを利用するための設定が必要です。

## ローカル設定

アドオンを追加し、開発環境からMailtrapを利用するためには、ローカルの環境変数を設定する必要があります。



<div class="callout" markdown="1">
`export` コマンドで設定することも可能ですが、ポータビリティは失われます。
</div>

[Procfile](wiki/procfile)に指定されたプロセスを管理する[Foreman](wiki/config-vars#local-setup)を使います。Foremanは環境変数を .env ファイルから読み込むので、mailtrapで利用する環境変数も、 .envファイルへ書き込みます。

    :::term
    $ heroku config -s | grep MAILTRAP >> .env
    $ more .env

<p class="warning" markdown="1">
Credentials and other sensitive configuration values should not be committed to source-control. In Git exclude the .env file with: `echo .env >> .gitignore`.
</p>

## Rails 3.xの例

config/environments/\*.rb の
ActionMailerの設定箇所を編集します。


    :::ruby
    if ENV['MAILTRAP_HOST'].present?
      ActionMailer::Base.delivery_method = :smtp
      ActionMailer::Base.smtp_settings = {
        :user_name => ENV['MAILTRAP_USER_NAME'],
        :password => ENV['MAILTRAP_PASSWORD'],
        :address => ENV['MAILTRAP_HOST'],
        :port => ENV['MAILTRAP_PORT'],
        :authentication => :plain
      }
    end

## Python/Djangoの例

settings.pyに以下の設定します。

    :::python
    EMAIL_HOST = ENV['MAILTRAP_HOST']
    EMAIL_HOST_USER = ENV['MAILTRAP_USER_NAME']
    EMAIL_HOST_PASSWORD = ENV['MAILTRAP_PASSWORD']
    EMAIL_PORT = ENV['MAILTRAP_PORT']
    EMAIL_USE_TLS = False

## ダッシュボード

ダッシュボードは、以下のようにCLIから開くことも出来ます。
    :::term
    $ heroku addons:open mailtrap
    Opening mailtrap for sharp-mountain-4005…

or by visiting the [Heroku apps web interface](http://heroku.com/myapps) and selecting the application in question. Select Mailtrap from the Add-ons menu.

また、[Heroku のWebサイト](http://heroku.com/myapps)からアプリケーションを選択し、利用中アドオンからMailtrapを選択することでも開けます。


<p><img src="https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/91-typus_preview.jpg" alt="dummy SMTP server. Mailtrap Heroku add-on." title="dummy SMTP server. Mailtrap Heroku add-on."/>
</p>

## アドオンの削除

Mailtrapアドオンは以下のCLIで削除できます。

<div class="warning" markdown="1">関連データは削除されないのでもとに戻すことが可能です。</div>

    :::term
    $ heroku addons:remove mailtrap
    -----> Removing mailtrap from sharp-mountain-4005... done, v20 (free)

## Support

All Mailtrap support and runtime issues should be submitted via on of the [Heroku Support channels](support-channels). Any non-support related issues or product feedback is welcome at [support@mailtrap.io](mailto:support@mailtrap.io).