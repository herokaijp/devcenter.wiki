Heroku上にある、いくつかのアプリケーションは自動でアーカイブされます。
<!-- Some apps on Heroku may be automatically archived. -->

アーカイブされる時は、アプリケーションはどのWebドメイン経由でもアクセスできなくなります。 特に、その`.herokuapp.com`ドメイン上にあるアプリケーションへのアクセスでは"No such app"レスポンスを返します。
<!-- When archived, an app won't be accessible via any web domain.  In particular, accessing the app on its `.herokuapp.com` domain will yield a "No such app" response. -->

現在アプリケーションは、[ユーザがデプロイを実行しなかったもの](git)だけアーカイブされるようになっています。つまり、空のアプリケーションであるか、テンプレートからアプリが作られ、変更されていないということです。
<!-- Currently apps are archived only if they have never had a [user-initiated deploy](git), i.e. they are empty apps or apps created from templates and never changed. -->

アプリケーションがアーカイブされたかどうかを調べるために、[Heroku CLI](articles/heroku-command)を使ってください。
<!-- Use the [Heroku CLI](articles/heroku-command) to determine whether an app has been archived: -->

```term
$ heroku apps:info -a example-app
=== example-app
Archived At:   2013-07-24 01:10 UTC
...
```

また、[Heroku Dashboard](https://dashboard.heroku.com/)からでもアーカイブの状態を調べる事が出来ます。
<!-- You can also inspect archived state in [Heroku Dashboard](https://dashboard.heroku.com/). -->

![screenshot showing archived app](https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/205-original.jpg)

アプリケーションは変更をデプロイすることでアーカイブ状態をやめることができます。詳細のためには、[getting started guide](articles/quickstart)を確認してください。
<!-- Apps can be un-archived by deploying any change to the application. See the [getting started guide](articles/quickstart) for details . -->