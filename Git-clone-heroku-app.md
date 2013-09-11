[Git](git)を使ってHerokuから既存のアプリケーションのソースをクローンするには、`heroku git:clone`コマンドを使用してください : 
<!-- To clone the source of an existing application from Heroku using [Git](git), use the `heroku git:clone` command: -->

    :::term
    $ heroku git:clone -a myapp

`myapp`をあなたのアプリケーション名に置き換えてください。
<!-- Replace `myapp` with the name of your app. -->

これは、あなたのソースとともにあなたのアプリケーションにちなんで名付けられた新しいディレクトリと完全なリポジトリの履歴を作成し、同様に更なる更新をしやすいように`heroku`というなのGitリモートを追加します。
<!-- This will create a new directory named after your app with its source and complete repository history, as well as adding a `heroku` git remote to facilitate further updates. -->

HerokuはGitのサービスを主にデプロイのために提供するとともに、便利なように提供される所からクローン出来るようになっています。私たちは、あなたがコードを[GitHub](https://github.com)のような別のGitリポジトリにホストし、オリジナルと同じように扱う事を強く推奨します。
<!-- Heroku provides the git service primarily for deployment, and the ability to clone from it is offered as a convenience. We strongly recommend you store your code in another git repository such as [GitHub](https://github.com) and treat that as canonical -->