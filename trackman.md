[Trackman](http://www.trackman-addon.com) is an [add-on](http://addons.heroku.com/trackman) that lets you keep your error and maintenance pages within your Ruby on Rails project and hosts them for you when you deploy to Heroku.

[Trackman](http://www.trackman-addon.com)は、Ruby on Railsのプロジェクト内に、エラーとメンテナンスの画面を提供し、Herokuへのデプロイ時にこれらの画面をホストする[アドオン](http://addons.heroku.com/trackman)です。


Don't spend time manually uploading and managing those pages separately:
これらの画面を手動でアップロードしたり、分けて管理することに時間を使わないで下さい。:

* They are part of your project and should be handled as such.
* Keep them versioned and modify them within your project.
* Deploy your app those pages will be synced to S3.
* Reference the assets you already created (images/js/css) in your app.

* これらの画面は、プロジェクトの一部です。そして、そのように扱われるべきものなのです。
* プロジェクト内で、バージョン管理と修正を行って下さい。
* アプリケーションをデプロイすることで、これらの画面がS3と同期されます。
* アプリケーションで既に作成済みのアセット（images/js/css）を参照して下さい。


## Provisioning the add-on
## アドオンの設定

Trackman can be attached to a Heroku application via the  CLI:
TrackmanはCLIを経由してHeroku上のアプリケーションへアタッチされます。:

<div class="callout" markdown="1">
A list of all plans available can be found [here](http://addons.heroku.com/trackman).
利用可能なプランの確認は<a href="http://addons.heroku.com/trackman">こちら</a>で行えます。
</div>

    :::term
    $ heroku addons:add trackman
    -----> Adding trackman to sharp-mountain-4005... done, v18 (free)

Once Trackman has been added a `TRACKMAN_URL`, `TRACKMAN_ERROR_PAGE_URL` and a `TRACKMAN_MAINTENANCE_PAGE_URL` settings will be available in the app configuration and will contain the provisioning information needed to serve and modify all the assets related to your maintenance and error pages. This can be confirmed using the `heroku config` command.

一度、Trackmanを追加さえしてしまえば、アプリケーションの設定で`TRACKMAN_URL`、`TRACKMAN_ERROR_PAGE_URL`、`TRACKMAN_MAINTENANCE_PAGE_URL`が利用可能となり、またメンテナンスとエラーページに関連した全てのアセットを提供、修正する際に必要となる設定情報が含まれることとなります。

    :::term
    $ heroku config | grep TRACKMAN
    TRACKMAN_URL    => https://user:pass@trackman-server/resourceid
    TRACKMAN_ERROR_PAGE_URL    => http://s3.amazon.com/trackman-bucket/app-id/path/to/your/page.html
    TRACKMAN_MAINTENANCE_PAGE_URL    => http://s3.amazon.com/trackman-bucket/app-id/path/to/your/page.

## Using with Ruby on Rails
## Ruby on Railsでの使用方法

Ruby on Rails applications will need to add the following entry into their `Gemfile` specifying the Trackman client library.
Ruby on Railsのアプリケーションでは、Trackmanのクライアントライブラリを明示するために、`Gemfile`に下記のエントリを追加する必要があります。

    :::ruby
    gem 'trackman'

Update application dependencies with bundler.
アプリケーションの依存関係をbundlerで更新して下さい。

    :::term
    $ bundle install

And setup Heroku's [error and maintenance page](error-pages#configure_application) config vars with `rake trackman:setup`.

そして、Herokuの[エラーとメンテナンスの画面](error-pages#configure_application)の設定変数を`rake trackman:setup`コマンドでセットアップして下さい。

<div class="callout" markdown="1">
Ruby on Rails 2.x applications should generate the required files with `./script/generate trackman` before.
Ruby on Rails 2.x のアプリケーションでは、事前に`./script/generate trackman`を実行することで、必要なファイルを生成する必要があります。
</div>

    :::term
    $ bundle exec rake trackman:setup
    overriding the required heroku configs MAINTENANCE_PAGE_URL and ERROR_PAGE_URL
    done! Thank you for using Trackman!

<div class="note" markdown="1">
If you already have custom maintenance or error page configs in `MAINTENANCE_PAGE_URL` or `ERROR_PAGE_URL` they will be copied to a config var of the same name with a `_bkp` suffix. 
For example: `ERROR_PAGE_URL` will be backed up into `ERROR_PAGE_URL_bkp`.

もし、既に`MAINTENANCE_PAGE_URL`や`ERROR_PAGE_URL`内に、カスタムのメンテナンスやエラーページを設定済みでしたら、`_bkp`と接尾辞の付いた同名の設定変数にコピーが行われます。例えば、`ERROR_PAGE_URL`は、`ERROR_PAGE_URL_bkp`へバックアップされます。

</div>

### Scaffold your maintenance pages
### メンテナンスページのScaffold

    :::term
    $ rails generate trackman:controller [name]

This will generate a special controller that, when on development, will create your maintenance pages for you when you execute its actions.
Because Rails 3 can handle 500 and 404 pages dynamically, the generator also adds the required route to handle them.
On Rails 2, it generates the 4 different static pages instead.

このコマンドは、特別なコントローラーを生成します。開発環境で、アクションを実行時メンテナンスページを生成します。
Rails 3は、500と404のページを直にハンドルするため、これらをハンドルするためのルートをジェネレーターが追加します。
Rails 2では、4つの異なる静的なページが代わりに生成されます。

The controller has class methods to filter the response output.  
You can find examples on how to use them within the controller itself.

コントローラは、レスポンスのアウトプットをフィルターするクラスメソッドを管理しています。
コントローラ自身を参照すれば、それらを使う方法の例を見つけることができるでしょう。

### Deploy changes
### デプロイの変更

Deploy the maintenance and error pages:
メンテナンスとエラーページのデプロイ:

    :::term
    $ git add public/503.html
    $ git add public/503-error.html
    $ git commit -a -m "Adding maintenance and error pages"
    $ heroku maintenance:on
    $ git push heroku master
    ...
    -----> Heroku receiving push
    -----> Launching... done, v3
           http://warm-frost-1289.herokuapp.com deployed to Heroku

    To git@heroku.com:warm-frost-1289.git
     * [new branch]      master -> master

<div class="note" markdown="1">
The following file conventions must be used: The maintenance page must exist at `public/503.html` and the error page at `public/503-error.html`.
</div>

<div class="note" markdown="1">
以下のファイル管理規約が適用されなければなりません。：メンテナンスのページは、`public/503.html`に存在する必要があります。エラーページは、`public/503-error.html`に存在する必要があります。
</div>


### Sync assets
### アセットの同期

<div class="callout" markdown="1">
If anything goes wrong, Trackman will fail silently and will not break your app.
</div>

<div class="callout" markdown="1">
何かしらの問題が起きたとしても、Trackmanはサイレントフェイル？し、アプリケーションを壊すことはないでしょう。
</div>


Trackman will sync on the boot of your application.
Trackmanは、アプリケーションの起動時に同期します。

### View changes
### ビューの変更

<div class="callout" markdown="1">
If it does not display the latest changes, make sure your browser is not using a cached version by starting a new session.
</div>

<div class="callout" markdown="1">
もし、最新の変更がブラウザ上に表示されない場合、お使いのブラウザが新規セッションを開始する際に、キャッシュを使っていない可能性があるので、設定を確認してみて下さい。
</div>


To verify the new maintenance pages, 
you can query it from your browser.

ブラウザから問い合わせすることで、新規のメンテナンスページを確認することが可能となります。


When you are done you can set maintenance back to off
作業が完了しましたら、メンテナンス（maintenance）をoffにすることが出来ます。

    :::term
    $ heroku maintenance:off

If you'd like to explicitly sync your error and maintenance pages you can manually invoke the sync task and see additional details as well.

もし、明示的にエラーページとメンテナンスページを同期させたいのであれば、手動でsyncタスクを呼び出せば可能となります。また、追加されている詳細の確認も可能となります。

    :::term
    $ heroku run rake trackman:sync

## Testing
## テスト

Confirm that it all worked by doing:
以下のように実行することで、全てが機能していることを確認して下さい。:

    :::term
    $ heroku maintenance:on

And checking your website to see your custom maintenance page. After verifying be sure to take the website off maintenance mode:

カスタムのメンテナンスページを確認するため、あなたのWebサイトをチェックして下さい。確認後、メンテナンスモードをoffにすることを忘れないで下さい。

    :::term
    $ heroku maintenance:off

## Migrating between plans

<div class="note" markdown="1">Application owners should carefully manage the migration timing to ensure proper application function during the migration process.</div>

Use the `heroku addons:upgrade` command to migrate to a new plan.

    :::term
    $ heroku addons:upgrade trackman:newplan
    -----> Upgrading trackman:newplan to sharp-mountain-4005... done, v18 ($49/mo)
           Your plan has been updated to: trackman:newplan

## Removing the add-on

Trackman can be removed via the  CLI.

<div class="warning" markdown="1">This will destroy all associated data and cannot be undone!</div>

    :::term
    $ heroku addons:remove trackman
    -----> Removing trackman from sharp-mountain-4005... done, v20 (free)

You will need to manually restore any custom `MAINTENANCE_PAGE_URL` or `ERROR_PAGE_URL` config vars after removing the add-on.

## Support

All Trackman support and runtime issues should be submitted via on of the [Heroku Support channels](support-channels). Any non-support related issues or product feedback is welcome [here](https://github.com/SynApps/trackman/issues).

## Additional resources

Additional resources are available at:

* [Trackman website](http://trackman-server.herokuapp.com/)
* [Trackman on github](https://github.com/SynApps/trackman)