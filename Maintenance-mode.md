<div class="callout" markdown="1">
デフォルトではメンテナンスモードのページはスタイルが適応されていません。もしカスタムデザインが必要な場合、[カスタムエラーページ](/articles/error-pages)を確認してください。
</div>

もし、大きなマイグレーションを伴うデプロイをしていたり、一定時間の間アプリケーションに対するアクセスを不可にする必要がある場合、メンテナンスモードでのHerokuのビルドを利用することができます。これは、あなたに[One-off Dyno](oneoff-admin-ps)の実行を許可しながらも、全ての訪問者に対して静的なページを表示させることができます。
<!-- If you're deploying a large migration or need to disable access to your application for some length of time, you can use Heroku's built in maintenance mode. It will serve a static page to all visitors, while still allowing you to run [one-off dynos](oneoff-admin-ps). --> 

使い方
-----

以下のように有効化します : 
<!-- Enable it like so: -->

    :::term
    $ heroku maintenance:on
    Enabling maintenance mode for myapp... done

アプリケーションの準備が一度整ったならば、メンテナンスモードを以下のように無効化することができます : 
<!-- Once your application is ready, you can disable maintenance mode with: -->

    :::term
    $ heroku maintenance:off
    Disabling maintenance mode for myapp... done

また、いつでもアプリケーションのメンテナンスステータスを確認することができます : 
<!-- At any time you can also check the maintenance status of an app: -->

    :::term
    $ heroku maintenance
    off

カスタマイズ
-------------

また、[エラーページ](error-pages)を使って、メンテナンスモードに入るときに表示する自分のコンテンツを作る事が出来ます。 
<!-- You can also create your own content to display when your application goes into maintenance mode using [Error Pages](error-pages). -->

使うためには、`MAINTENANCE_PAGE_URL`を設定してください : 
<!-- To use, set your `MAINTENANCE_PAGE_URL`: -->

    :::term
    $ heroku config:set MAINTENANCE_PAGE_URL=http://s3.amazonaws.com/your_bucket/your_maintenance_page.html

完全な詳細は[エラーページのドキュメント](error-pages)を確認してください。
<!-- See the [Error Pages docs](error-pages) for full details. --> 

Dynoの実行
-------------

メンテナンスモードの有効化、または無効化は、通常Dynoの実行を変えることはありません。Web Dynoはその前の状態同様動き続けますが、[ルータ](http-routing)によってリクエストがブロックされることによってHTTPリクエストを受信しなくなります。Worker Dynoなどの別のタイプのDynoもまた、動き続けます。
<!-- Enabling or disabling maintenance mode generally doesn't alter running dynos. Web dynos continue to run as before, but won't receive HTTP requests because the requests are blocked by the [routers](http-routing). Dynos of other types, such as worker dynos, will also continue to run. -->

いくらかの場合、メンテナンスモードが有効の時にDynoの数を減らしたいと思うかもしれません。例えば、マイグレーション中にバックグラウンドのプロセスが動いていないことが必要なデータベースのマイグレーションを実行している場合などです。`heroku scale`を使ってDynoの数を減らす事が出来ます : 
<!-- In some cases you may want to scale down dynos when maintenance mode is enabled, for example if you are running a database migration that requires background jobs not be processed while the migration is running. You can scale down dynos using `heroku scale`: -->

    :::term
    $ heroku maintenance:on
    Enabling maintenance mode for myapp... done
    $ heroku scale worker=0
    Scaling worker processes... done, now running 0

もし、メンテナンスモードを有効化した後にDynoの数を減らす場合、アプリケーションに対するトラフィックを戻す前に、Dynoの数を元に戻すのを忘れないでください。
<!-- If you do scale down dynos after enabling maintenance mode, be sure to scale them back up before returning traffic to the app. -->

`heroku run`を使って、メンテナンスモードが有効な間でも普通に[One-off Dyno](https://devcenter.heroku.com/articles/oneoff-admin-ps)を実行することができます。
<!-- You can run [one-off dynos](https://devcenter.heroku.com/articles/oneoff-admin-ps) as usual while maintenance mode is enabled using `heroku run`. -->
