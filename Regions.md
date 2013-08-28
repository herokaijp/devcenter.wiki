<p class="warning" markdown="1">
この記事は[ベータ版の機能](heroku-beta-features)について説明をしています。機能は、一般利用の前に変更になる可能性があります。
</p>

Herokuは地理的に、[アメリカとヨーロッパ](#data-center-locations)の２カ所の地域で利用可能です。
<!-- Heroku is available in two geographic regions: the [US and EU](#data-center-locations). -->

エンドユーザにとっての遅延を最小化するよう、あなたのアプリケーションの地域を選択することができます。例えば、あなたのユーザが主にヨーロッパにいる場合、ヨーロッパで動いている方が彼らにとって早くなるでしょう。
<!-- You can choose your app's region to minimize latency for your end users. I.e. if your users are primarily in Europe your app will be faster for them if it's running in Europe. -->

## Heroku Toolbelt

この記事で説明している機能を使うためには、[Heroku Toolbelt](https://toolbelt.heroku.com/)がインストールされている必要があります。[Toolbeltがインストールされているかを確認し](https://devcenter.heroku.com/articles/heroku-command#installing-the-heroku-cli)、`heroku update`を使って最新バージョンに更新してください。
<!-- You must have the [Heroku Toolbelt](https://toolbelt.heroku.com/) installed to use the features described in this article. [Verify your toolbelt installation](https://devcenter.heroku.com/articles/heroku-command#installing-the-heroku-cli) and update it to the latest version with `heroku update`. -->

## 地域の選択

特に指定が無ければ、全てのアプリケーションはアメリカで作成されます。別の地域を指定する場合は、アプリケーション作成時に`--region`フラグを使用します : 
<!-- Unless specified, all apps will be created in the `us` region. To specify a different region, use the `--region` flag when creating the app: -->

    :::term
    $ heroku create --region eu
    Creating calm-ocean-1234... done, region is eu
    http://calm-ocean-1234.herokuapp.com/ | git@heroku.com:calm-ocean-1234.git
    Git remote heroku added

<p class="note" markdown="1">
既存のアプリケーションも新しい地域に[移設する](app-migration)ことができます
</p>

アプリケーションの地域を確認するためには、`heroku info`コマンドの`Region`属性を確認します : 
<!-- To verify the app's region, check the `Region` attribute of the `heroku info` command: -->

    :::term
    $ heroku info
    === calm-ocean-1234
    Git URL:       git@heroku.com:calm-ocean-1234.git
    Owner Email:   user@test.com
    Region:        eu
    Repo Size:     164M
    ...

全ての利用可能な地域を一覧で表示します : 
<!-- List all available regions with: -->

    :::term
    $ heroku regions
    === regions
    eu  Europe
    us  United States

## アドオン

地域をサポートしているアドオンは、アプリケーションと同じ地域に配備されます。通常通り、配備してください : 
<!-- Add-ons with region support will be provisioned in the same region as the app. Provision them as you normally would: -->

    :::term
    $ heroku addons:add heroku-postgresql

あなたのアプリケーションに少ない遅延での接続を求めないようなアドオンは、あなたのアプリケーションの地域が利用可能でない場合にデフォルトの地域に配備されます。もし、アドオンが*遅延に対し厳格*でかつ、アプリケーションと同じ地域を*利用可能でない*場合、配備は失敗するでしょう : 
<!-- Add-ons that don't require a low-latency connection to your app will be provisioned in the default region if unavailable in your app's region. If an add-on *is* latency sensitive and *is not* available in the same region as your app, provisioning will fail: -->

    :::term
    $ heroku addons:add cloudcounter
    Adding cloudcounter on calm-ocean-1234... failed
    !     This app is in region eu, cloudcounter:basic is only available in region us.

### サポートされているアドオン

コマンドラインとWebの両方から、あなたのアプリケーションの地域をサポートするアドオンを探す事が出来ます。コマンドラインを使ってヨーロッパ地域をサポートするアドオンを探す場合は、以下のコマンドを実行してください : 
<!-- You can find add-ons supporting your app's region using both the CLI and the web interface. To find add-ons supported in the `eu` region using the CLI, run this command: --> 

    :::term
    $ heroku addons:list --region=eu

[addons.heroku.com](https://addons.heroku.com/) 上では、検索窓を使って、["europe"](https://addons.heroku.com/?q=europe)と検索することで、ヨーロッパ地域をサポートしたアドオンを探す事ができます。さらに絞って検索することもできます、例えばヨーロッパ地域をサポートするRedisのアドオンを、["Redis europe"](https://addons.heroku.com/?q=Redis%20europe)と検索することで探す事ができます。
<!-- On [addons.heroku.com](https://addons.heroku.com/) you can use the search box to find add-ons that support the `eu` region by searching for ["europe"](https://addons.heroku.com/?q=europe). You can narrow your search further, for example to Redis add-ons that support the `eu` region by searching for ["Redis europe"](https://addons.heroku.com/?q=Redis%20europe). -->

## デプロイとDyno

アプリケーションは生成時に指定された地域にデプロイされます。いつも通り、[Gitでアプリケーションをデプロイしてください](git) : 
<!-- Apps are deployed to the region specified on creation. [Deploy your app with git](git), as usual: -->

    :::term
    $ git push heroku master

[One-off Dyno](https://devcenter.heroku.com/articles/one-off-dynos) もまた同様にアプリケーションが作られた地域で実行されます。また、ジョブを実行するためにOne-off Dynoを使用する[Heroku Scheduler](https://addons.heroku.com/scheduler)などの副次的なサービスも同じことが言えます。
<!-- [One-off dynos](https://devcenter.heroku.com/articles/one-off-dynos) are also run in the region where the app was created. This is also true of secondary services such as [Heroku Scheduler](https://addons.heroku.com/scheduler) that provision one-off dynos to execute jobs. -->

## カスタムドメイン

アメリカ地域外で実行しているアプリケーションに[カスタムドメイン](custom-domains)を追加する方法は、アメリカ地域内のアプリケーションにドメインを追加するのと変わりません。以下のCNAMEレコードをあなたのDNSプロバイダのコントロールパネルに追加してください（あなたのHerokuアプリの名前の代わりに`example`を使っています）。
<!-- Adding [custom domains](custom-domains) to apps running outside the `us` region is the same as addin domains to apps in the `us` region. Add the following CNAME record in your DNS provider's control panel (substituting `example` with the name of your Heroku app). -->

<table>
  <tr>
    <th>Type</th>
    <th>Name</th>
    <th>Target</th>
  </tr>
  <tr>
    <td>CNAME</td>
    <td>www</td>
    <td>example.herokuapp.com</td>
  </tr>
</table>

これで、`www.example.com`に向いている全てのトラフィックは`example.herokuapp.com`に向かいます。
<!-- This will route all traffic addressed to `www.example.com` to `example.herokuapp.com`. -->

<p class="warning" markdown="1">
Herokuでは[Aレコードはサポートされていません](avoiding-naked-domains-dns-arecords)。もし、"example.com"のようなApexドメインをHerokuに持ちたい場合は、ApexドメインをCNAMEにマッピングすることができるように、DNSプロバイダからALIASか似たようなレコードを使用することが必要です。
</p>

## SSL

SSLを利用するために、あなたのアプリケーションのための[SSLエンドポイント](ssl-endpoint)を用意し、SSL証明書をアップロードしてください。
<!-- To utilize SSL, provision an [SSL Endpoint](ssl-endpoint) for your application and upload your SSL certs. -->

    :::term
    $ heroku addons:add ssl
    Adding ssl on example... done, v1 ($20/mo)
    Next add your certificate with `heroku certs:add PEM KEY`.
    Use `heroku addons:docs ssl` to view documentation.

    $ heroku certs:add server.crt server.key
    Resolving trust chain... done
    Adding SSL Endpoint to example... done
    example now served by example.herokuapp.com

もしあなたのカスタムドメインが適切に設定されていれば、追加のDNS設定は求められません。（これは、`tokyo-123.herokussl.com`のようなドメインを使う事を求める、アメリカ地域の振る舞いと異なります。）。これで、全ての`www.example.com`へのトラフィックはSSLを使って提供できるようになりました。
<!-- If your custom domain is properly configured, no additional DNS configuration is required (this differs from the `us` region behavior, which requires using a domain like `tokyo-123.herokussl.com`). All traffic to `www.example.com` can now be served over SSL. -->

## データセンターの場所

<table>
  <tr>
    <th>地域の名前</th>
    <th>データセンターの場所</th>
  </tr>
  <tr>
    <td>アメリカ</td>
    <td>amazon-web-services::us-east-1</td>
  </tr>
  <tr>
    <td>ヨーロッパ</td>
    <td>amazon-web-services::eu-west-1</td>
  </tr>
</table>

## セーフハーバーとデータの存在

しかしながら、それぞれのサポートされている地域は地理的に独立したプラットフォームの実行を表しているのであって、あなたのアプリケーションのデータの物理的な存在からいかなる憶測も立てるべきではありません。
<!-- Although each supported region represents a geographically isolated platform runtime, no assumptions should be made about the physical residency of your application data. -->

あなたのアプリケーションとは違う場所にデータが保存されている、以下の場合について考慮してください : 
<!-- Consider the following cases where data is stored in a different location than your app: -->

* いくつかの遅延に対して厳格でないアドオンは、アプリケーションとは別の地域に配備される可能性ががあります。
* アプリケーションのログは、[Logplex](logplex)から提供され、現在はアメリカで保持されています。
* [PG Backup](https://addons.heroku.com/pgbackups)のスナップショットはアメリカで保持され、そして[WAL files](http://www.postgresql.org/docs/current/static/wal-intro.html)は継続的にアメリカに送信されています。
* 全てのコマンドライン上のコマンドとあなたのアプリケーションの管理をしている間のHerokuの[コントロールサーフェスAPIs](http://www.heroku.com/how/command)の物理的な場所についてはいかなる保証もしません。

<!-- 
* Some non-latency sensitive add-ons can be provisioned in a different region as your app. 
* Application logs are routed to [Logplex](logplex), currently hosted in the US.
* [PG Backup](https://addons.heroku.com/pgbackups) snapshots are stored in the US, and [WAL files](http://www.postgresql.org/docs/current/static/wal-intro.html) continuously sent to the US.
* No guarantees are made about the physical location of Heroku's [control surface APIs](http://www.heroku.com/how/command) through which all CLI commands and the management of your applications occur.
-->

リージョンのベータ版はデータの保護問題に取り組むようには設計されていません、このため、セーフハーバーの範囲内であることを保証した物ではありません。あなたのデータを管理する法律ではなく、ユーザの場所を起点とした地域を選択するようにしてください。
<!-- The public beta of Regions is not designed to address data protection issues and, for this reason, is not Safe Harbor certified. Please choose a region based on the location of your users, not the laws that govern your data. -->

## 既存のアプリケーションの移行

既存のアプリケーションは[新しい地域へ移行できます](app-migration)。
<!-- Existing applications can [migrate to a new region](app-migration). -->
         
        