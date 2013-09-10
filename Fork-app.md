HerokuのPostgresのデータ、設定変数、アドオンを含んだ、既存のアプリケーションをコピーするためには`heroku fork`コマンドを使ってください。
<!-- Use `heroku fork` to copy an existing application, including add-ons, config vars, and Heroku Postgres data. -->

これは、それぞれのアプリケーションにとって、[一つ以上の環境](multiple-environments)を持つための一般的な方法です。例えば、それぞれのアプリケーションに置けるステージングやプロダクション環境とともに、いくつかの開発段階で機能のための一時的なテスト環境をいくつか用意する事があると思います。アプリケーション間での同一性を確保するために、プロダクション環境からのフォークで新しくアプリケーションを作りましょう。
<!-- It is a common practice to maintain [more than one environment](multiple-environments) for each application. For example, a staging and production environment for each app along with any number of ephemeral test environments for features in various stages of development. To ensure parity across applications, create new apps as forks from the production environment. -->

<p class="warning" markdown="1">
フォークされたアプリケーションは`heroku fork`を実行したユーザのアカウントで作られます。フォークしたユーザはアプリケーションのオーナーとなり、そのアプリケーションの変更に対しての責任が発生します。このため、もしアプリケーションが有料情報を含んでいた場合、あなたのアカウントは認証される必要がでてきます。
</p>
<!-- p class="warning" markdown="1">
Forked applications are created in the account of the user executing `heroku fork`. The forking user will be the owner of the app and responsible for any application charges. For this reason, your account needs to be verified if the application you're forking contains paid resources.
</p -->

## 設定

ここで説明する機能を使うには、[Heroku Toolbelt](https://toolbelt.heroku.com/)がインストールされている必要があります。[Toolbeltのインストールを完了し、](https://devcenter.heroku.com/articles/heroku-command#installing-the-heroku-cli)、そして`heroku update`を使って最新版に更新してください。
<!-- You must have the [Heroku Toolbelt](https://toolbelt.heroku.com/) installed to use the features described here. [Verify your toolbelt installation](https://devcenter.heroku.com/articles/heroku-command#installing-the-heroku-cli) and update it to the latest version with `heroku update`. -->

## アプリケーションのフォーク

<p class="note" markdown="1">
このガイド用に、元のアプリケーションは`sourceapp`と呼び、新しくフォークするアプリケーションは`targetapp`と呼ぶ事にします。
</p>

<div class="callout" markdown="1">
古いアプリケーション上にある有料プランのアドオンは、新しいアプリケーション上では同じ有料プランとして配備されます。フォークした後でアップグレードやダウングレードをすることで、必要に応じてアドンのプランを調整してください。
</div>

targetappを作るために`heroku fork`を実行し、すべてのHeroku Postgresのデータと環境変数を新しいアプリケーションにコピーし、、そして同じプランのアドオンを全て配備し直します。データベースの大きさによってはこの処理はいくらかの時間を要します。
<!-- Invoke `heroku fork` to create the target app, copy all Heroku Postgres data and config vars to the new app, and re-provision all add-ons with the same plan. Depending on the size of your database this process may take some time. -->

<p class="warning" markdown="1">
Heroku Postgresのデータだけは自動で新しいアプリケーションにコピーされます。他の全てのアドオンは単に再配備されるため、これらのサービスのために必要なエクスポート／インポート用のデータは手動で管理する必要が出てきます。
</p>

<div class="callout" markdown="1">
`targetapp`を自分で作らないでください。`heroku fork`はtargetappをフォークの処理の過程で作成します。
</div>

    :::term
    $ heroku fork -a sourceapp targetapp
    Creating fork targetapp... done
    Copying slug... done
    Adding pgbackups:plus... done
    Adding heroku-postgresql:dev... done
    Creating database backup from sourcapp... .. done
    Restoring database backup to targetapp... .. done
    Copying config vars... done
    Fork complete, view it at http://targetapp.herokuapp.com/

デフォルトとは違う[リージョン](regions)にアプリをフォークする場合は、`--region` フラグを使ってください : 
<!-- To fork an app to a non-default [region](regions), use the `--region` flag: -->

    :::term
    $ heroku fork -a sourceapp targetapp --region eu

### アドオンの失敗

いくつかのアドオンは、それらがもう利用不可能である場合に配備に失敗する可能性があります。
<!-- Some add-ons may fail provisioning if they're no longer available. -->

    :::term
    $ heroku fork -a sourceapp targetapp
    Creating fork targetapp... done
    Copying slug... ........ done
    Adding airbrake:developer... done
    Adding bonsai:test... skipped (not found)
    ...

もし元々のプランが存在しなくなっているせいで、アドオンが配備できなくなった場合、sourceappのプランをアップグレードした上でフォークを再実行してください。
<!-- If the add-ons can't be provisioned because the original plan no longer exists, upgrade the plan on the source app and retry the fork. -->

<div class="callout" markdown="1">
もし既に`heroku fork`を実行している場合、もう一回実行する前にtargetappを破棄する必要が出てきます: `heroku destroy -a targetapp`
</div>

    :::term
    $ heroku addons:upgrade bonsai:starter -a sourceapp
    Upgrading to bonsai:starter on sourceapp... done, v207 (free)

## 手動でのアドオンの設定

配備した後に、追加で設定が必要なアドオンがいくつかあります。おそらくアドオンの一覧に載っていない物もあるので、手動で設定を入力したアプリのアドオンは、よく見直すようにしてください。
<!-- There are some add-ons that require additional configuration after provisioning. There may be others beyond the add-ons listed so please review your app's add-ons for any that have manually entered configuration. -->

### Heroku Postgres

全てのアプリケーション上のHeroku Postgres データベースは`sourceapp`からtargetappへとコピーされます。これはpg_backupsを通して行われ、Heroku Postgres のフォークとしてフォークする事はしません。これに対してフォロワー（のDB）がある場合、ことは結果としてリーダーとなるDBをフォローしていない、重複するコピーを生むこととなります。

<!-- All Heroku Postgres databases on your application will be copied from your `sourceapp` to your target app. This is done through pg_backups and does not take advantage fork Heroku Postgres forks. If you have followers this will result in duplicate copies that are not currently following your leader database.  -->

もし`DATABASE_URL`の値が`sourceapp`上で手動で設定されていた場合、例えば他のアプリケーションとデータベースを共有する場合や`?pool=10`のようなパラメータを追加したいなどに、`targetapp`に何のぶれも無くコピーされます。別のことばでいうならば、`targetapp`は`sourceapp`と同じデータベースを使うように設定されます。
<!-- If the `DATABASE_URL` value was manually set on `sourceapp`, for instance to share a database with another app or to add a parameter like `?pool=10`, its value will copied to `targetapp` verbatim. In other words, `targetapp` will be configured to use the same database as `sourceapp`. -->

もしこれが望んだ挙動でないのならば、`heroku pg:promote`を使用し、かわりに`targetapp`用の特別なデータベースを使うようにします。
<!-- If this is not the desired functionality, use `heroku pg:promote` to use the database provisioned specifically for `targetapp` instead. -->

### カスタムドメイン

カスタムドメインは一度に一つのアプリケーションにしか対応しないため、どのカスタムドメインもフォークの過程としてコピーされることはありません。もし[カスタムドメイン](custom-domains)をあなたの新しい環境で使いたい場合は、これらを自分自身で追加し、同様に必要なDNSの追加をする必要がでてきます。
<!-- Since custom domains can only belong to a single app at a time, no custom domains are copied as part of the forking process. If you want to use [custom domains](custom-domains) in your new environment you will need to add them yourself as well as make the necessary DNS additions. -->

### SSL

<p class="warning" markdown="1">
もしフォークしたアプリがSSLを使う必要がない場合、不必要な変更を避けるため、`heroku addons:remove ssl`を使ってアドオンを削除してください。
</p>

フォークの処理で`targetapp`上の[SSL Endpoint](ssl-endpoint)が再配備されますが、あなたの代わりに証明書を追加してくれる訳ではありません。もしあなたのアプリケーションがSSL付きのカスタムドメインを使っている場合、`targetapp`上の[SSL endpointに新しい証明書を追加する](https://devcenter.heroku.com/articles/ssl-endpoint#provision-the-add-on)必要があります。
<!-- Although the forking process re-provisions the [SSL Endpoint](ssl-endpoint) on `targetapp` it does not add any certs on your behalf. If your app uses custom domains with SSL you need to add [new certs to your SSL endpoint instance](https://devcenter.heroku.com/articles/ssl-endpoint#provision-the-add-on) on `targetapp`. -->

    :::term
    $ heroku certs:add server.crt server.key -a targetapp
    Resolving trust chain... done
    Adding SSL Endpoint to targetapp... done
    example now served by tokyo-1234.herokussl.com

HTTPS経由でリクエストを受け取るために、この新しいエンドポイントのURLを利用している新しいDNS CNAMEレコードを追加してください。
<!-- Add a new DNS CNAME record utilizing this new endpoint URL to serve requests via HTTPS. -->

<table>
  <tr>
    <th>Type</th>
    <th>Name</th>
    <th>Target</th>
  </tr>
  <tr>
    <td>CNAME</td>
    <td>www</td>
    <td>tokyo-1234.herokussl.com</td>
  </tr>
</table>

### Scheduler

[Heroku Scheduler](https://addons.heroku.com/scheduler)アドオンでは、ジョブのスケジュールを手動で移す必要があります。`sourceapp`と`targetapp`の両方のSchedulerのダッシュボードを開いて差分を確認しながら、ジョブを手動でコピーしてください。
<!-- The [Heroku Scheduler](https://addons.heroku.com/scheduler) add-on requires that the job schedule be manually transferred. Open the scheduler dashboard for both `sourceapp` and `targetapp` side-by-side to view the diffs and manually copy the jobs. -->

    :::term
    $ heroku addons:open scheduler -a sourceapp
    $ heroku addons:open scheduler -a targetapp

## デプロイ

あなたのアプリケーションをフォークしても、自動であたらしいGitのリポートを現在のプロジェクト内に作成してくれるわけではありません。`targetapp`をデプロイするためには、自分自身でGitのリモートを作る必要があります。`heroku info`を使って、新しいアプリケーションのGitのURLを確認し、手動で設定してください。
<!-- Forking your application doesn't automatically create a new git remote in your current project. To deploy to `targetapp` you will need to establish the git remote yourself. Use `heroku info` to retrieve the Git URL of the new application and the set it manually. -->

    :::term
    $ heroku info -a targetapp
    === targetapp
    ...
    Git URL:       git@heroku.com:targetapp.git
    ...

`targetapp`のデプロイ用URLを表す`forked`という名前のGitリモートを追加します。
<!-- Add a git remote named `forked` representing the deploy URL for `targetapp`. -->

    :::term
    $ git remote add forked git@heroku.com:targetapp.git

以下のコマンドで新しい環境へデプロイします : 
<!-- Deploy to the new environment with: -->

    :::term
    $ git push forked master

もし新しいアプリをデフォルトのデプロイ先として設定したい場合は、Gitリモートの名前を変更することができます。
<!-- If you wish to make the new app the default deployment target you can rename the git remotes. -->

    :::term
    $ git remote rename heroku old
    $ git remote rename forked heroku

## フォークしたアプリの状態

フォークしたアプリケーションは可能な限り元のアプリケーションに近い状態に成っていますが、しかしながらいくつか違いがあります。
<!-- Forked apps are as close to the source app as possible. However, there are some differences. -->

### Gitリポジトリ

フォークするとき、フォークされたアプリケーションの中で現在実行中のスラッグが新しいアプリケーションへとコピーされます。古いアプリケーションのGitリポジトリの内容は新しいアプリケーションのGitリポジトリへコピー_されません_。
<!-- When forking, the slug currently running in the forked app is copied to the new app. The Git repository contents of old app are _not_ copied to the Git repository of the new app. -->

### Dyno

フォークしたアプリケーションは、新しく作るアプリケーションのように、一つのWeb DynoとWorker Dynoなどの他のDynoが無い状態で構成されるデフォルトの[Dyno 編成](https://devcenter.heroku.com/articles/scaling#dyno-formation)が組まれます。
<!-- Forked applications are similar to new apps in that they are scaled to the default [dyno formation](https://devcenter.heroku.com/articles/scaling#dyno-formation) consisting of a single web dyno and no worker or other dynos. -->

ニーズに合わせて、フォークしたアプリケーションのDynoを拡張しましょう : 
<!-- Scale your forked application's dynos to meet your needs: -->

    :::term
    $ heroku ps:scale web=1 worker=1 -a targetapp

### コラボレータ

元のアプリケーションからは、どのユーザもフォークしたアプリへと転送される事はありません。コラボレータは自分で追加する必要があります。
<!-- No users from the source app are transferred over to the forked app. You need to add collaborators yourself. -->

    :::term
    $ heroku sharing:add colleague@example.com -a targetapp

### データベースのフォロワー

フォークの処理は`sourceapp`に存在する全てのデータベースをコピーしますが、[フォーク](https://devcenter.heroku.com/articles/heroku-postgres-fork)/[フォロー](https://devcenter.heroku.com/articles/heroku-postgres-follower-databases)の関係は維持しません。無関係なデータベースは削除し、フォークとフォロワーを手動で作り直してください。
<!-- The forking process copies all databases present on `sourceapp` but does not retain any [fork](https://devcenter.heroku.com/articles/heroku-postgres-fork)/[follow](https://devcenter.heroku.com/articles/heroku-postgres-follower-databases) relationships between them. Remove extraneous databases yourself and manually re-establish any forks or followers. -->

### ラボの機能

`sourceapp`上のいかなる有効な[Herokuラボ](https://devcenter.heroku.com/categories/labs)の機能も、`targetapp`上では有効化されません。
<!-- Any enabled [Heroku Labs](https://devcenter.heroku.com/categories/labs) features on `sourceapp` are not re-enabled on `targetapp`. -->