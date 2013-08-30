プロダクションチェックはあなたのアプリケーションの設定が、オプションではあるけども高いレベルで推奨される、ある基準の集合に適しているかを確かめます。あなたのアプリケーションの設定が最大限アップタイムであるための助けに成っているか、それを確かにするのを簡単にします。更にこれで、アップタイムでいることに貢献する要素を確認し理解することが出来るツールを持てるようになります。
<!-- Production Check tests your app’s configuration against a set of optional—but highly recommended—criteria. It makes it easy to ensure that your app’s configuration lends itself to maximum uptime. Moreover, it ensures that you have tools available for understanding and monitoring the factors that contribute to uptime. -->

## あなたのアプリケーションの確認方法 <!-- How to Check Your App --> 

プロダクションチェックを実行するために、Herokuのダッシュボードのあるアプリケーションのヘッダ部分にある「Run Production Check」のリンクをクリックします。
<!-- To run Production Check, click the “Run Production Check” link in the header for any app in the Heroku Dashboard. -->

![Heroku Production Check](https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/166-original.jpg?1366938447 'Heroku Production Check')

プロダクションチェックは利用可能性を確認したり、維持したりするために推奨される一連のテストをあなたのアプリケーション上で実行します。それぞれの確認項目はリソースと関係する便利なリンクを含みます。
<!-- Production Check will run a series of tests on your app recommended for maintaining and monitoring availability. Each check includes useful links to related resources. -->

## Cedar

[Cedar](cedar)はHerokuの最もパフォーマンスがあり堅牢なスタックで、すべてのアプリケーションにとって推奨されます。Cedarにはプラットフォームのエンジニアリングと利用可能性に関する努力のほとんどが集中しています。
<!-- [Cedar](cedar) is recommended for all applications and is Heroku's most performant and robust stack. Cedar is the focus of the majority of the platform engineering and availability efforts. -->

今あなたのアプリケーションがデプロイされているスタックを指定するためには、`heroku stack`コマンドを使用します。
<!-- To determine what stack your application is currently deployed to, use the `heroku stack` command. -->

    :::term
    $ heroku stack -a ha-app
    === ha-app Available Stacks
      bamboo-mri-1.9.2
      bamboo-ree-1.8.7
    * cedar

まだCedarを使っていない場合は、[アプリケーションの移行](cedar-migration)を検討してください。
<!-- If you are not yet on Cedar, consider [migrating your application](cedar-migration). -->

## Dynoの冗長性

ミッションクリティカルなアプリケーションでいるために、最低でも２つのWeb Dynoを稼働させることは、悲惨な出来事の間でも利用可能性を維持できる確率をあげます。複数のDynoはまた別の物理的な基盤（例えば、隔離されたAWSの利用可能地域）で実行される可能性が高く、更なる冗長性を与えます。
<!-- Running at least 2 web [dynos](dynos) for any mission-critical app increases the probability that the app will remain available during a catastrophic event. Multiple dynos are also more likely to run on different physical infrastructure (for example, separate AWS Availability Zones), further increasing redundancy. -->

現在あなたのアプリケーションでどのタイプのDynoがどれだけ稼働しているかを確認するためには`heroku ps`コマンドを、そしてDynoの冗長性を増やすためには`heroku ps:scale`を使います。
<!-- Use the `heroku ps` command to determine how many dynos of each type your app is currently running and `heroku ps:scale` to increase dyno redundancy. -->

    :::term
    $ heroku ps -a ha-app
    === web:
    web.1: up for 17m

    $ heroku ps:scale web+2
    Scaling web processes... done, now running 3

これは`web`Dynoだけでなく、 [backgroundやworker](background-jobs-queueing)のDynoにも同様に適応されます。
<!-- This applies to `web` dynos but also any [background or worker](background-jobs-queueing) dynos as well. -->

## DNS と SSL

Cedarスタック上のアプリケーションは、`app-name.herokuapp.com`を指す[CNAMEレコード](custom-domains#custom-subdomains)を持っているべきです。SSLが必要な場合、[SSLエンドポイント](https://devcenter.heroku.com/articles/ssl-endpoint)を設置し、`endpoint-name.herokussl.com`へ、あなたのCNAMEレコードを指してください。別の設定では結果的に利便性を損なう事になるでしょう。
<!-- Apps on the Cedar stack should have [CNAME records](custom-domains#custom-subdomains) pointing to `app-name.herokuapp.com`. When SSL is required, provision an [SSL Endpoint](https://devcenter.heroku.com/articles/ssl-endpoint) and point your CNAME records to `endpoint-name.herokussl.com`. Any other configuration will result in reduced availability. -->

<div class="warning" markdown="1">
Apexドメイン(他には、裸の、根っこの、そして裸のドメインとして知られているドメイン)はAレコードを使って設定されるべきではありません。サブドメインのリダイレクトやCNAMEのような機能を使って[適切にルートドメインのDNSを設定してください](apex-domains)。
<!-- Apex domains (otherwise known as bare, root and naked domains) should not be configured using A-records. [Properly configure the root domain DNS](apex-domains) using CNAME-like functionality or subdomain redirection. -->
</div>

`host`コマンドライン機能を使って、あなたのDNSレコードが適切に設定されているかどうかを素早く確認することができます。
<!-- You can quickly determine if your DNS records are properly configured using the `host` command-line utility. -->

    :::term
    $ host www.example.com
    www.example.com is an alias for nara-1234.herokussl.com.
    nara-1234.herokussl.com is an alias for elb002776-242519199.us-east-1.elb.amazonaws.com.
    elb002776-242519199.us-east-1.elb.amazonaws.com has address 107.21.240.226
    …

エイリアスが、`www.example.com`から`app-name.herokuapp.com`か`endpoint-name.herokussl.com`にマッピングされていることを確認できるはずです。
<!-- You should see an alias mapping from `www.example.com` to either `app-name.herokuapp.com` or `endpoint-name.herokussl.com`. -->

## プロダクション環境のデータベース

もし仕事でHerokuを使っている場合、プロダクション-グレードの[Heroku Postgres database](https://addons.heroku.com/heroku-postgresql)を使用するべきです。
<!-- If you run your business on Heroku, you should use a production-grade [Heroku Postgres database](https://addons.heroku.com/heroku-postgresql). -->

<div class="note" markdown="1">
プロダクション仕様のHeroku PostgresはCraneから始まり、Mechaプランまで拡張して行きます。*開発者、初心者プランはプロダクション仕様のデータベースではありません。*
<!-- The Heroku Postgres production tier starts with Crane and extends through to the Mecha plan. *Dev and Starter plans are not production databases*. -->
</div>

サービスのプロダクション版は最も高いアップタイムが期待でき、自動のヘルスチェック、データスナップショットとフォークやフォローを含んだ一歩先の機能を含みます。
<!-- The production tier of service achieves the highest expected uptime and includes automated health checks, data snapshots and advanced features such as fork and follow. -->

    :::term
    $ heroku pg:info -a ha-app
    === HEROKU_POSTGRESQL_RED
    Plan:        Ronin
    Status:      available
    Data Size:   5.9 MB
    Tables:      0
    PG Version:  9.1.4
    Fork/Follow: Available
    Created:     2012-07-13 16:59 UTC
    Maintenance: not required

もしアプリケーションがノンリレーショナルデータストアを必要賭する場合、[Amazon DynamoDB](http://aws.amazon.com/dynamodb/)は高い利用可能性を持つデータストアとしての、別の素晴らしい候補です。
<!-- If your application requires a non-relational data store, [Amazon DynamoDB](http://aws.amazon.com/dynamodb/) is another great candidate for highly available data storage. -->

## 可視性とモニタリング

あなたのアプリケーションの利用可能性を向上させる前に、あなたはアプリケーションの状態に対する優れた検知能力と反応能力を備えているべきです。これはいろいろなツールを使って達成する事が出来ます。
<!-- Before improving the availability of your app, you should have excellent awareness of, and reactivity to, the state of your app. This can be accomplished with a variety of tools. -->

### アプリのモニタリング

[New Relic](newrelic)であなたのアプリケーションの全ての時間のパフォーマンスを確認し、細部まで見る事ができます。サービス内の悪化によって、利用可能性の損失が事前に起こるたくさんのケースがあります。
<!-- [New Relic](newrelic) allows you to monitor, and drill into, the performance of your app over time. There are many cases in which a loss in availability is preceded by a degradation in service. -->

![New Relic](https://dl.dropbox.com/u/674401/devcenter/newrelic.png)

観察している適切な期間の中で、あなたのアプリケーションの適切な動作上の境界線を作ったり、あなたのシステムが適切に動かなくなり始めたときに通知するアラートを設定しましょう。
<!-- Over a reasonable period of observation, establish normal operating boundaries for your application and set up alerts to notify you when your system is beginning to deviate. -->

あなたのアプリケーションが確かな状況で動いているかどうかと、どこか一番もろいかをより理解するために、New Relicの豊かなグラフィックとパフォーマンスの分析能力を使いましょう。これらの観察は、変わりやすい期間の悪化のまわりで動かし、診断するのに役立ちます。
<!-- Use New Relic's rich graphing and performance analysis capabilities to better understand how your application behaves in certain circumstances and where it is most brittle. These observations can help you diagnose and work around degradations in periods of instability. -->

### Log Monitoring

Herokuの[アドオンマーケットプレイス](https://addons.heroku.com/)は、あなたのアプリケーションの[ログストリーム](logging)に対して、消費したり、保存したり、道具を提供する多くのサービスを含んでいます。クレジットカードによるサインアップの成功のような、関心があるイベントのログを取る事で、異常なアクティビティを知らせるためのこれらのサービスを使う事が出来ます。問題があがった時は、これはまたログイベントのヒストリを検索できることで、デバッグを簡素化してくれます。
<!-- The Heroku [add-on marketplace](https://addons.heroku.com/) includes many services that consume, store and provide instrumention against your application's [log stream](logging). By logging interesting events, like successful credit card signups, you can use these log services to alert you of unusual activity. When problems do arise they also simplify debugging by allowing you to search the history of your log events. -->

[Papertrail](https://papertrailapp.com/)は、あなたのログデータのパターンを基準としたアラートを提供してくれるようなサービスの例です。あなたのアプリの中のイベントとエラーの検索アラートを設定し、Librato, PegerDuty, Campfireを統合させましょう。検索アラートはHerokuのエラーコードやあなたのアプリケーションの関心のあるイベントの為になります。
<!-- [Papertrail](https://papertrailapp.com/) is an example of such a service that provides alerting based on patterns in your log data. Setup a search alert for errors & events within your app and integrate with Librato, PagerDuty, and Campfire. The search alert can be for Heroku error codes or interesting events in your app. -->

![Papertrail](https://dl.dropbox.com/u/674401/devcenter/Screen%2520Shot%25202012-07-12%2520at%25209.16.png)