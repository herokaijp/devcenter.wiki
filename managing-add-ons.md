Herokuのアドオンに関しては、[コマンドラインのインターフェース](heroku-command)、または、web上にあるHerokuのダッシュボードを使用することで管理することが可能です。

コマンドラインのインターフェースを使用する
---------------

アプリケーション内で使用しているアドオンは、`heroku addons`コマンドを実行することで、一覧として参照することが可能です。

    :::term
    $ heroku addons
    newrelic:gold
    heroku-postgresql:dev

### アドオンの追加方法:

    :::term
    $ heroku addons:add newrelic:standard
    Adding newrelic:standard on myapp...done, v27 (free)
    Use `heroku addons:docs newrelic:standard` to view documentation

### アドオンの削除方法:

    :::term
    $ heroku addons:remove newrelic:standard
    Removing newrelic:standard from myapp...done, v27 (free)

### アドオンの更新方法:

    :::term
    $ heroku addons:upgrade newrelic:professional
    Upgrading newrelic:professional to myapp... done, v28 ($0.06/dyno/hr)
    Use `heroku addons:docs newrelic:professional` to view documentation   

### アドオンのダウングレードの方法:

    :::term
    $ heroku addons:downgrade newrelic:standard
    Downgrading to newrelic:standard on myapp... done, v27 (free)
    Use `heroku addons:docs newrelic:standard` to view documentation.

### アドオンのダッシュボードをオープンする方法（ブラウザが起動される）:

    :::term
    $ heroku addons:open newrelic
    Opening newrelic:professional for myapp.

ダッシュボードを使用する
---------------

### インストール済みアドオンのリスト化:
現在、各アプリケーションにインストール済みのアドオンをリストで確認するには、[Heroku Dashboard](https://dashboard.heroku.com)を訪問し、各アプリケーションの名前をクリックするか、アプリケーション毎のページにあるリソースタブをクリックして下さい。

### アドオンの追加方法:
[アドオンのカタログページ](https://addons.heroku.com) を訪問し、アドオンを探した後、インストールを実行して下さい。

### アドオンの削除方法:
各アプリケーション毎のページにあるリソースタブから、アドオンを探し、名前の横にある削除用のアイコンをクリックして下さい。その後で、アドオンを完全に削除するために、画面下部にある「Apply Changes」ボタンをクリックして下さい。

![Remove add-on resources](https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/68-original.jpg?1348681909 'Remove add-on resources')

### アドオンの設定方法:
各アプリケーション毎のページにあるリソースタブから、設定を行いたいアドオンを探し、名前をクリックして下さい。こうすることで、アドオンの設定変更が行えるページへ遷移します。
