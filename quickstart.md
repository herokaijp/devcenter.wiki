[Heroku](http://heroku.com/how) は多様性のあるクラウドアプリケーションプラットフォームです。Herokuを使えば、サーバーのことは全く考える必要がありません。[あなたの好きな言語](http://devcenter.heroku.com/articles/cedar#supported_languages_and_frameworks)から好きな言語で開発することが出来き、バックエンドには[SQL](http://devcenter.heroku.com/articles/database) や [NoSQL](http://addons.heroku.com/mongohq) データベース, [Memcached](http://addons.heroku.com/memcache)、 [その他いろいろなアドオン](http://addons.heroku.com/)といったリソースをアドオンで利用可能です。アプリケーションの管理は Heroku コマンドラインツールを用いて行います。アプリケーションのデプロイには、バージョン管理システムの[Git](http://devcenter.heroku.com/articles/git)を用います。すべては、[Heroku インフラストラクチャー](http://heroku.com/how)の上で動作しています。

では始めましょう。

## ステップ 1: 登録

[登録](https://api.heroku.com/signup)にてHerokuアカウントを作成します。もしすでにアカウントをお持ちの場合はこのステップはスキップして下さい。

## ステップ 2: Heroku Toolbeltをインストール

あなたの開発環境に適した[Heroku Toolbelt](https://toolbelt.heroku.com/)をインストールします。

The toolbelt は、Herokuでアプリケーションを作成・管理するためのCLIツールである[Heroku クライアント](http://devcenter.heroku.com/categories/command-line)や、ローカルでアプリケーションを動作させるために便利な Foreman、Herokuにアプリケーションをデプロイするために必要なバージョン管理システムgitが含まれています。

## ステップ 3: ログイン

Toolbeltをインストールしたら、コマンドラインツールからheroku コマンドを入力して下さい。そして、Herokuアカウント作成時に入力したEメールアドレスとパスワードを入力してログインして下さい。


    :::term
    $ heroku login
    Enter your Heroku credentials.
    Email: adam@example.com
    Password: 
    Could not find an existing public key.
    Would you like to generate one? [Yn] 
    Generating new SSH public key.
    Uploading ssh public key /Users/adam/.ssh/id_rsa.pub

プロンプトでエンターを押し、すでにお持ちの`ssh`の公開鍵または作成したものをアップロードして下さい。これは後ほどコードをデプロイする際に使います。

## ステップ 4: アプリケーションをデプロイする

以下のサポートされている言語やフレームワークの、最初デプロイ手順を選んで始めてみましょう。

<table>
  <tr>
    <th colspan="2">はじめましょう</th>
  </tr>
  <tr>
    <td style="text-align: left; width: 50%;"><a href="https://github.com/herokaijp/devcenter/wiki/clojure">Clojure</a></td>
    <td style="text-align: left"><a href="https://github.com/herokaijp/devcenter/wiki/facebook">Facebook</a></td>	
  </tr>
  <tr>
    <td style="text-align: left"><a href="https://github.com/herokaijp/devcenter/wiki/java">Java</a>, <a href="https://github.com/herokaijp/devcenter/wiki/spring-mvc-hibernate">Spring</a> or <a href="https://github.com/herokaijp/devcenter/wiki/play">Play</a></td>
    <td style="text-align: left"><a href="https://github.com/herokaijp/devcenter/wiki/nodejs">Node.js</a></td>
  </tr>
  <tr>
    <td style="text-align: left"><a href="https://github.com/herokaijp/devcenter/wiki/python">Python</a> or <a href="https://github.com/herokaijp/devcenter/wiki/django">Django</a></td>
    <td style="text-align: left"><a href="https://github.com/herokaijp/devcenter/wiki/ruby">Ruby</a> or <a href="https://github.com/herokaijp/devcenter/wiki/rails3">Rails</a></td>
  </tr>
  <tr>
    <td style="text-align: left"><a href="https://github.com/herokaijp/devcenter/wiki/scala">Scala</a></td>
    <td></td>
  </tr>
</table>
