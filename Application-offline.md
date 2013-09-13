あなたのアプリケーションはいくつかの理由によって、ダウンタイムを経験していると思います。
この記事はあなたが問題を解決するために原因や出来る事を見つけるのに役立つでしょう。

<!--Your application may be experiencing downtime for a number of reasons.
This article will help you discover why and what you can do to remedy
the problem. -->

## あなたのアプリケーションのログの確認

最初のステップは[アプリケーションのログ][logging]を確認することです。
Herokuのエラーと同様、一般的なアプリケーションのエラーの多くはあなたのアプリケーションの
ログに残ります。ログを見るためには以下を実行してください : 

<!-- The first step is to check your [application's logs][logging]. Many
common application errors as well as Heroku's errors are printed to your
applications logs. To view your logs, run: -->

    :::term
    $ heroku logs

Ruby on Railsを含むたくさんのフレームワークは、エラーがある場合にアプリケーション用のデフォルトの
エラー画面を提供することに注意しましょう。問題が[Herokuのエラーコード][errorcodes]によるものだった場合に使われる
[Herokuのエラーページ][errorpage]と比較する事ができます。
<!-- Note that many frameworks, including Ruby on Rails, will serve a default
error page for your application when there are errors. You can compare
this to [Heroku's error page][errorpage] which is used when one of
[Heroku's error codes][errorcodes] is the cause of the issue. -->

もしログにHerokuのエラーコードがあったら、この問題の原因を調査するべきです。
私たちの[これらのエラーに対する説明][errorcodes]は、調査を始めるにはもっともいいスタート地点です。
<!--If your logs show one of Heroku's error codes, you should investigate
the cause of this issue. Our [descriptions of these errors][errorcodes]
is the best place to start.-->

## アプリケーションの再起動
問題がすぐに現れない場合は、アプリケーションを再起動し、 [ログの末尾を確認して][logging]、
もう一度ブラウザでアプリケーションを確認してみるのも役に立ちます。
<!-- If the problem is not immediately present, it can also be helpful to
restart your application, [tail your logs][logging], and then try
viewing your application in a web browser. -->

    :::term
    $ heroku restart
    $ heroku logs --tail

いくつかのアプリケーションの問題は再起動によって解決されます。例えばアプリケーションが
データベースに対するスキーマ変更の後に再起動されることが必要であったり、
[直近の Herokuのメンテナンス][status]がアプリケーションに対して影響を与えている場合です。
<!-- Some application issues are solved by restart. For example, your
application may need to be restarted after a schema change to your
database, or if [recent Heroku maintenance][status] affected your
application. -->

## curlを使用したテスト

<p class="callout" markdown="1">
もしあなたのコンピュータでcurlが無い場合、ブラウザからcurlを実行できるように
[http://hurl.it/](http://hurl.it)を使う事が出来ます。
</p>

いくつかの問題はcurlを使う事で検出可能です : 
<!-- A number of issues can be detected using curl: -->

    :::term
    $ curl -v http://example.herokuapp.com/

<p class="note" markdown="1">
`herokuapp.com`というホスト名と、さらにあなたのカスタムドメインをテストする事は、
問題があなたのカスタムドメインにあるのか、アプリケーションにあるのかを決断するのに
役立つでしょう。
</p>

あなたが発見するだろう、いくつかの一般的をいかに並べています : 
<!-- Some common issues you may discover are: -->

* HTTPステータスコード、500エラーは、アプリケーションによって返されたエラーを示しています。
  詳細を探るためにHerokuのログを確認してください。
<!-- An HTTP 500 error code indicates an error returned by your
  application. Check your Heroku logs for more details. -->

* HTTPステータスコード、503エラーは、Herokuのエラーコードを示しています。
  受け取ったエラーコードをログで確認し、さらなる情報をえるために[Herokuのエラーコードのドキュメント][errorcodes]
  を参照してください。
<!-- An HTTP 503 error code indicates a Heroku error code. Check your logs for
  the error code you received and reference our [Heroku error code
  documentation][errorcodes] for further information. -->

* DNSエラー (`could not resolve host`) はHeroku上で使われる[あなたのカスタムドメインを適切に設定][customdomains]
  することによって解決されるべきです。[SSLを使っている場合は代わりの方法が適応される事に注意してください][ssl]。
<!-- DNS errors (`could not resolve host`) should be resolved by correctly
  [setting up your custom domain][customdomains] for use on Heroku. Note
  that [alternate instructions apply if you are using SSL][ssl]. -->

* 証明書エラー、またはSSLの使用に関する他のエラーは私たちの[SSLのドキュメント][ssl]
  を参照してください。
<!--Certificate errors, or other errors relating to using SSL, should
  refer to our [SSL documentation][ssl]. -->

## アプリケーションの健康状態の確認

Herokuはアプリケーションの健康状態を確認するために使えるいくつかのツールを提供しています。
<!-- Heroku provides several additional tools to check the health of your application. -->

* Dynoの現在の状態を確認するために、`heroku ps`を使用してください。`heroku scale`を
  使う事であなたの[Dyno構成][scale]を調整することができます。
<!-- Use `heroku ps` to check the current status of your dynos. You can
  adjust your [dyno formation][scale] using `heroku scale`. -->

* あなたのアプリケーションに対して行われた最近の変更を`heroku releases`で確認してください。
  必要であれば、[以前のリリースにロールバック][releases]することができます。
<!-- Check `heroku releases` for recent changes made to your application.
  You can [rollback to an older release][releases] if necessary. -->

* [New Relic][]のようなアドオンをモニタリングすることはあなたのアプリケーションの
  健康状態を確認する素晴らしい方法です。受信したリクエストやレスポンスタイムにある
  大きな変化は[あなたのアプリケーションをスケールする][scale]、または[大きなデータベースへ
  マイグレートする][cache size]必要性を示してくれるでしょう。
<!-- A monitoring add-on like [New Relic][] is an excellent way of keeping
  an eye on your application's health. A large change in requests
  recieved or response time may indicate that you need to [scale
  your application][scale] or [migrate to a larger database][cache size]. -->

## プロダクションアプリケーション向けのアドバイスの見直し

あなたのアプリケーションは、Herokuアプリケーションがプラットフォーム上でどのように実行されている
のかを変更するのかによって緩和されたほうが良い問題に、影響を受けている事でしょう。
[プロダクションチェック][production check]はあなたのアプリケーションがプロダクション環境で
プラットフォーム上で実行する準備が整っているかを確かな物にするための素晴らしいツールです。
<!-- Your application may be affected by an issue that would best be mitigated
by modifying how your Heroku application is running on the
platform. [Production Check][production check] is a great tool for ensuring that
your app is ready to run on the platform in production. -->

## プラットフォームの状態の確認

現在置きている、または最近あった出来事が、あなたのアプリケーションを利用不可に、または
不安定な状態にしてしまうことがあります。[Herokuのステータスサイト][status]を確認して、
あなたのアプリケーションに影響がないかどうかを見てみてください。
<!-- An active or recent incident could cause your application to be
unavailable or unstable. You should check [Heroku's status site][status]
to see if your application is affected. -->

## 問い合わせ

もしまだ、なぜあなたのアプリケーションが落ちているのかが特定できない場合は、
私たちへ[サポートチャンネル][]経由で連絡をください。
<!-- If you are still unable to determine why your application is down,
get in touch with us via our [support channels][]. -->

[status]: https://status.heroku.com/
[errorcodes]: https://devcenter.heroku.com/articles/error-codes
[customdomains]: https://devcenter.heroku.com/articles/custom-domains
[ssl]: https://devcenter.heroku.com/articles/ssl-endpoint
[errorpage]: http://s3.amazonaws.com/heroku_pages/error.html
[サポートチャンネル]: https://devcenter.heroku.com/articles/support-channels
[logging]: https://devcenter.heroku.com/articles/logging
[scale]: https://devcenter.heroku.com/articles/scaling
[New Relic]: https://devcenter.heroku.com/articles/newrelic
[migrate data]: https://devcenter.heroku.com/articles/migrating-data-between-plans
[cache size]: https://devcenter.heroku.com/articles/cache-size
[production check]: https://devcenter.heroku.com/articles/production-check
[releases]: https://devcenter.heroku.com/articles/releases