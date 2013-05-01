[Papertrail](http://addons.heroku.com/papertrail) is an [add-on](http://addons.heroku.com) providing hosted log aggregation and management, including real-time tail, search, and alerts on application and platform logs.

[Papertrail](http://addons.heroku.com/papertrail)は、リアルタイムでの追跡、検索、アプリケーションとプラットフォームのログ上のアラートを含む、ホストされたログの集積と管理を提供する[アドオン](http://addons.heroku.com)です。


Adding log management to an application provides truly realtime app visibility, faster troubleshooting, elegant alerting optimized for Heroku, and painless archives. Papertrail is accessible via Web browser, command-line client, and HTTP API.

ログ管理のアドオンをアプリケーションへ追加することは、リアルタイムにアプリケーションの状況を把握することが可能となり、トラブル発生時の対応がより迅速となり、Herokuに最適化されたエレガントなアラートを提供し、容易にアーカイブしてくれます。Papertrailは、Webブラウザ、クライアントからのコマンドライン、HTTP APIを介してアクセスすることが可能です。


Logs can be generated from any [language](https://devcenter.heroku.com/categories/language-support) or [buildpack](https://github.com/herokaijp/devcenter/wiki/buildpacks) and are automatically routed to Papertrail. No code changes are necessary.

ログはHerokuがサポートしている[プログラミング言語](https://devcenter.heroku.com/categories/language-support)、または、[buildpack](https://devcenter.heroku.com/articles/buildpacks)から生成可能で、自動的にPapertrailへルートされます。コードの変更は一切不要です。

## Provisioning the add-on
## アドオンの設定

Papertrail can be attached to a Heroku application via the CLI:
PapertrailはCLIを経由してHeroku上のアプリケーションへアタッチされます。:

<div class="callout" markdown="1">
A list of all plans available can be found [here](http://addons.heroku.com/papertrail).
</div>

<div class="callout" markdown="1">
利用可能なプランの確認は[ここ](http://addons.heroku.com/papertrail)で行えます。
</div>


    :::term
    $ heroku addons:add papertrail
    -----> Adding papertrail to sharp-mountain-4005... done, v18 (free)

After attaching the Papertrail add-on, provisioning is automatic. No app changes are needed.
Papertrailをアタッチ語の設定は全て自動化されています。アプリケーションの変更は必要ありません。

All app and Heroku output should begin appearing in Papertrail within 10 seconds, and be realtime thereafter. Activation is typically immediate but may take up to 5 minutes to start.

アプリケーションとHerokuのアウトプットは、10秒以内にPapertrail上へ記録され始めるでしょう。それ以降はリアルタイムで記録されて行きます。アクティベーションは概して迅速ですが、5分程度を要します。


## Accessing logs
## アクセスのログ

Here are four ways to access or open logs:
ログへのアクセス、及び開封には、4通りの方法があります。:

* [Dashboard](#dashboard) (primary)
* [`heroku` plugin to tail and search](#-plugin-to-tail-and-search)
* [Bookmarkable URL](#bookmarkable-url)
* [Command-line shortcut](#commandline-shortcut)

* [ダッシュボード](#dashboard) (primary)
* [追跡と検索用の`heroku`プラグイン](#-plugin-to-tail-and-search)
* [ブックマークへのURL登録](#bookmarkable-url)
* [コマンドラインによるショートカット](#commandline-shortcut)


### Dashboard
### ダッシュボード

<div class="callout" markdown="1">
For more information on the Papertrail dashboard, see [help.papertrailapp.com](http://help.papertrailapp.com/).
</div>

<div class="callout" markdown="1">
Papertrailのダッシュボードに関する詳細な情報は、[help.papertrailapp.com](http://help.papertrailapp.com/)を参照して下さい。
</div>


The Papertrail dashboard allows you to tail and search logs and configure the service, such as saving searches and alerts.

Papertrailダッシュボードは、ログの追跡と検索、そしてPapertrail自体の設定を許可します。Papertrailの設定には、検索結果とアラート情報をどのように保存するかと言ったものがあります。


To access the dashboard, visit the [Heroku apps web interface](https://dashboard.heroku.com/apps), select the application in question, and then select Papertrail from the Add-ons list.

ダッシュボードのアクセスには、Herokuアプリケーション用の[Webインターフェース](https://dashboard.heroku.com/apps)を訪問して下さい。該当するアプリケーションを選択し、アドオンのリストからPapertrailを選択して下さい。

The dashboard can also be accessed via the CLI:
ダッシュボードへは、CLIを経由してアクセスすることも可能です。:

    :::term
    $ heroku addons:open papertrail
    Opening papertrail for sharp-mountain-4005…

### `heroku` plugin to tail and search
### 追跡と検索用の`heroku`プラグイン

Papertrail provides an optional plugin to tail and search logs from the `heroku` command-line utility. To use it, install Papertrail's [Heroku plugin](https://github.com/papertrail/papertrail-heroku-plugin) on your local workstation(s).

Papertrailは、`heroku`コマンドラインからログの追跡と検索を可能とするオプションのプラグインを提供しています。これらを使用するには、ローカルの端末にPapertrailの[Heroku用プラグイン](https://github.com/papertrail/papertrail-heroku-plugin)をインストールして下さい。


<p class="note">This is optional and runs on your personal workstation(s), not as part of your Heroku app.</p>
<p class="note">これらはオプションで、個人の端末上で実行されます。Heroku上のアプリケーションの一部となるわけではありません。</p>


    :::term
    $ heroku plugins:install https://github.com/papertrail/papertrail-heroku-plugin

The plugin adds a `heroku pt:logs` command. See [plugin README](https://github.com/papertrail/papertrail-heroku-plugin) for usage.

プラグインが、`heroku pt:logs`コマンドを追加します。利用方法に関しては、[プラグインのREADME](https://github.com/papertrail/papertrail-heroku-plugin)を参照して下さい。

### Bookmarkable URL
### ブックマークへのURL登録

To browse directly to your app's events on Papertrail, use the URL format:
Papertrail上に記録されたアプリケーションのイベントを直に参照するには、URL形式を使用して下さい。:

    https://api.heroku.com/myapps/<app name>/addons/papertrail:<plan name>
    https://api.heroku.com/myapps/<アプリケーション名>/addons/papertrail:<Papertrailのプラン名>

This URL uses heroku.com single sign-on without needing to navigate heroku.com. For example, for the app `sharp-mountain-4005` which subscribes to `papertrail:choklad`, bookmark this URL:

このURLは、heroku.comへのシングルサインオンを使います。heroku.com内を行ったり来たりする必要はありません。例えば、`sharp-mountain-4005`という名称のアプリケーションがあったとして、`papertrail:choklad`のプランを利用している場合、以下のURLをブックマーク登録して下さい。:

    https://api.heroku.com/myapps/sharp-mountain-4005/addons/papertrail:choklad

### Command-line shortcut
### コマンドラインによるショートカット

To open Papertrail's Web interface from the command-line, run `heroku addons:open papertrail`. For example:
コマンドラインからPapertrailのWebインターフェースを起動するには、`heroku addons:open papertrail`を実行して下さい。以下のようになります。:

    :::term
    $ heroku addons:open --app sharp-mountain-4005 papertrail

Your preferred browser will load Papertrail. To add a `pt` bash alias which does this, run:
デフォルトに設定しているブラウザが、Papertrailをロードするでしょう。この動作を行う`pt` bashをエイリアスに追加するには、下記を実行して下さい。:

    :::term
    $ echo "alias pt='heroku addons:open --app sharp-mountain-4005 papertrail'" >> ~/.bashrc


## Account status
## アカウントのステータス

To see account status, access Papertrail via the Dashboard and click the Account menu option.
アカウントのステータスを参照するには、ダッシュボード経由でPapertrailへアクセスし、アカウントのメニューをクリックして下さい。

## Migrating between plans
## 各種プラン間でのマイグレート

<div class="note" markdown="1">Application owners should carefully manage the migration timing to ensure proper application function during the migration process.</div>

<div class="note" markdown="1">アプリケーションの管理者は、マイグレーションを行っている期間中のアプリケーションの機能を保証するために、マイグレーションのタイミングを慎重に検討するべきです。</div>

Use the `heroku addons:upgrade` command to migrate to a new plan. Upgrading and downgrading plans will not affect existing logs other than as necessary to apply the new plan options.

`heroku addons:upgrade`コマンドを使い、新規プランへマイグレートして下さい。必要に応じて新規プランのオプションを申し込む場合以外で、プランのアップグレード、及びダウングレードが既存のログへ影響を与えることはありません。

    :::term
    $ heroku addons:upgrade papertrail:newplan
    -----> Upgrading papertrail:newplan to sharp-mountain-4005... done, v18 ($29/mo)
           Your plan has been updated to: papertrail:newplan

## Removing the add-on
## アドオンのリムーブ

Papertrail can be removed via the  CLI.
Papertrailは、CLI経由でリムーブすることが可能です。

<div class="warning" markdown="1">This will destroy all associated data and cannot be undone!</div>
<div class="warning" markdown="1">この行為は、関連する全てのデータを破壊し、元に戻すことが出来ませんので、注意して下さい！</div>

    :::term
    $ heroku addons:remove papertrail
    -----> Removing papertrail from sharp-mountain-4005... done, v20 (free)

Before removing Papertrail, a data export can be performed by downloading logs from the Archives page.
Papertrailをリムーブする前に、アーカイブページからログがダウンロードされ、データのエクスポートが実行されます。

## Support
## サポート

All Papertrail support and runtime issues should be submitted via one of the [Heroku Support channels](support-channels). Any non-support related issues or product feedback is welcome: join [support chat](https://papertrailapp.com/chat), email [support@papertrailapp.com](mailto:support@papertrailapp.com), or visit [help.papertrailapp.com](http://help.papertrailapp.com).

Papertrailへのサポートとランタイムの問題は全て、[Heroku Support channels](support-channels)を経由して提示して下さい。サポート対象外の問題やプロダクトへのフィードバックに関しても、歓迎しています。[サポートのチャット](https://papertrailapp.com/chat)へ参加して下さい。[support@papertrailapp.com](mailto:support@papertrailapp.com)へのemailも歓迎します。または、[help.papertrailapp.com](http://help.papertrailapp.com)を訪問して下さい。

