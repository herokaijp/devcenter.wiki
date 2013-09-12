あなたのソースコードをHerokuへプッシュするときに、ビルドはあなたが指定した言語用のBuildpackを使って処理をされます。たまに、ローカルでビルドしたコードがHerokuへプッシュした際に問題を抱える事があります。こういう状況の場合、問題をデバッグする一番良い方法はHerokuでビルドがどのように行われているのかを理解し、あなたのローカルの開発環境とHerokuとの間での、開発/製品の同一性をより近い下野にすることです。
<!-- When you push your source code to Heroku a build will be performed by the buildpack for your specific language. On occasion you may find that code which builds locally has issues when you push to Heroku. In these situations the best way to debug the problem is to understand how builds work on Heroku and drive towards the closest dev/prod parity you can get between your local development environment and Heroku. -->

## Herokuでのビルド

あなたのコードを実行する正確な手順はあなたの言語用のビルドパックの中にあります。ビルドの概要はそれぞれの言語やフレームワークのHerokuのサポートを説明した記事の中にも発見する事が出来ます。
<!-- The exact steps that are run to build your code can be found in the buildpack for your language. An overview of the build can also be found in the article describing Heroku's support for each language/framework: -->

* [Java](https://devcenter.heroku.com/articles/java-support#build-behavior)
* [Scala](https://devcenter.heroku.com/articles/scala-support#build-behavior)
* [Play Framework](https://devcenter.heroku.com/articles/play-support#build-behavior)

## ローカルでのHerokuのビルドの機能性のマッチング

それぞれのビルドパックはあなたのコードをビルドするためのもっとも一般的なコマンドを実行しようと試みます。これはあなたが普段行っている処理を使ってローカルでビルドする、またはほとんどの場合、Heroku上でもビルドする何かを予想できる理由です。しかしながら問題に遭遇した場合の最適なアプローチは、Herokuがあなたのコードをビルドしている状態と、可能な限り近い形でローカルビルドを合わせようとすることで、失敗をローカルで再現しようとする事です。違いが見つかるいくつかの一般的な領域が存在するはずです。
<!-- Each buildpack attempts to use the most common command for building your code. This is why you can expect something that builds locally using your usual process to also build on Heroku most of the time. However when you run into an issue the best approach is to try to reproduce the failure locally by attempting to make your local build match how Heroku is going to build your code as closely as possible. There are some common areas where differences are found. -->

### ビルドコマンド

上で述べたように、何のコマンドが、そしてどのオプションがあなたのコードをビルドするために使われているかを確認するために、あなたが選んだ言語かビルドパックのためのサポート記事を見るようにしてください。ローカルでこれを会わせる事が大切な第一歩です。
<!-- As mentioned above. Be sure to look at our support article for your chosen language or the buildpack to see what command and which options are used to build your code. Matching this locally is an important first step. -->

### ローカルビルドキャッシュ

ほとんどのビルドシステムは、ビルドの高速化の為に、一度集めた依存ファイル群を保持しておくローカルビルドキャッシュを利用しています。もし、依存ファイルのあるバーションをローカルでビルドしていたなら、ビルドキャッシュの中に存在しているでしょうが、Herokuがアクセスできるパブリックなリポジトリの中には無いはずです。Herokuで起こるようなビルドをローカルで再現するために、ローカルのビルドキャッシュを一度クリアした状態でビルドを試してみた方がいいでしょう。これはあなたのビルドツールによって変わってきます。
<!-- Most build systems will take advantage of a local build cache to speed up builds by holding on to dependencies once they've been retrieved. If you've built a certain version of a dependency locally it may be present in your build cache, but not in any public repository that Heroku can access. In order to reproduce a build locally that is like what will happen on Heroku you should try building with a clean local build cache. This will differ based on your build tool. -->

__Maven__

以下のフラグをビルドコマンドに加える事で、Mavenの実行を別のローカルのリポジトリに向けさせる事が出来ます : 
<!-- You can point maven to a different local repository by adding this flag to your build command: -->

    mvn -Dmaven.repo.local=/path/to/repo

空のディレクトリから、あなたのローカルリポジトリを指すようにしてください。
<!-- Just point your local repo at an empty temporary directory. -->

__SBT or Play 2.x__

以下のフラグをビルドコマンドに加える事で、Mavenの実行を別のローカルのリポジトリに向けさせる事が出来ます : 
<!-- You can point maven to a different local repository by adding this flag to your build command: -->

    sbt -Dsbt.ivy.home=/path/to/repo clean compile stage

空のディレクトリから、あなたのローカルリポジトリを指すようにしてください。
<!-- Just point your local repo at an empty temporary directory. -->

### 依存ファイルのキャッシングプロキシ

ビルドの処理を高速化するために、いくつかのデフォルトのビルドパックは、ビルドが行われるデータセンタとのレイテンシが低いファイルストアの中に一般的な依存ファイルをキャッシュするs3positoryと呼ばれるプロキシを使用します。
<!-- In order to speed up the build process some default buildpacks use a proxy called s3pository that caches common dependencies in a file store that is low latency to the datacenter where the builds take place. -->

s3positoryはMavenのようなリポジトリのためのプロキシです。依存ファイルがターゲットが設定されたs3positoryから回収される時、リポジトリは依存ファイルに関する確認がされます。依存ファイルが存在した場合は、レイテンシが低い場所へとコピーされから返されます。この先のリクエストはソースのリポジトリへリクエストを送るのではなく、ファイルストアから返却されるようになります。ターゲットリポジトリへのリクエストはまた同時に、さらなるスピード改善のために認められた結果を最も早い結果を返します。s3positoryについてもっと学ぶために[source repo](https://github.com/heroku/s3pository)を見てみてください。
<!-- s3pository is a proxy for Maven style repositories. When a dependency is retrieved from s3pository configured target repositories are checked for the dependency. When the dependency is found it is copied to the low latency store and returned. Future requests will be returned from the file store rather than sending a request to the source repository. Requests to target repositories are also made concurrently with the fastest returned result being accepted for further speed improvement. To learn more about s3pository have a look at the [source repo](https://github.com/heroku/s3pository). -->

#### ローカルでのs3positoryの使用

Heroku上のビルドが行っているのと同じ方法で、s3positoryを使用するためにあなたのローカルビルドを設定する事が出来ます。さらにより良い開発環境／プロダクション環境の同一性を提供しながら、これはあなたのローカルのビルドを高速化します。これを行うためのステップはあなたがどのツールを使用するかに依存しています。
<!-- You can set up your local builds to use s3pository the same way that builds on Heroku do. In addition to providing better dev/prod parity this is likely to speed up your local builds. The steps to do this depend on which build tool you're using. -->

__Maven__

Javaのビルドパックは、もっとも一般的なJavaの依存ファイルのリポジトリをs3positoryへ向けているデフォルトの[setting.xml](http://s3.amazonaws.com/heroku-jvm-langpack-java/settings.xml)を使っています。あなたのローカルビルドでs3positoryを使うために、この[setting.xml](http://s3.amazonaws.com/heroku-jvm-langpack-java/settings.xml)を使用する事が出来ます。やらなければ行けない事は、setting.xmlをあなたのローカルのMavenリポジトリのディレクトリにコピーする事だけです。(普通は ~/.m2 です。)
The Java buildpack uses a default [settings.xml](http://s3.amazonaws.com/heroku-jvm-langpack-java/settings.xml) that points the most common Java dependency repositories to s3pository. You can use this [settings.xml](http://s3.amazonaws.com/heroku-jvm-langpack-java/settings.xml) to use s3pository in your local builds. All you have to do is copy the settings.xml to your local maven repository directory (usually ~/.m2)

__SBT or Play 2.x__

Scalaのビルドパックはs3positoryに向いている必要な回収機構を追加するプラグインを使用します。このプラグインをローカルで使用するために、[Scalaファイル](https://raw.github.com/heroku/heroku-buildpack-scala/master/opt/HerokuPlugin.scala)をあなたのアプリケーションのプロジェクトディレクトリか、全てのビルドに適応させるために~/.sbt/pluginsに、コピーしてください。
<!-- The Scala buildpack uses a plugin that adds the necessary resolvers to point to s3pository. To use this plugin locally simply copy [the Scala file](https://raw.github.com/heroku/heroku-buildpack-scala/master/opt/HerokuPlugin.scala) to the project directory in your app or to ~/.sbt/plugins to affect all builds. -->

## Herokuでs3positoryを省略

もしs3positoryが問題を起こしているという事を発見した場合、Herokuビルドをs3positoryを使用せずに実行することができます。s3positoryを利用しているそれぞれのビルドパックは、それを外出しにしたブランチをもっています。
<!-- If you find that s3pository is causing an issue with your build you can run your Heroku build without using s3pository. Each buildpack that makes use of s3pository has a branch that excludes it. -->

#### Java ビルドパック

    $ heroku config:set BUILDPACK_URL='http://github.com/heroku/heroku-buildpack-java.git#no-s3pository'

#### Scala/Play 2.0 ビルドパック

    $ heroku config:set BUILDPACK_URL='http://github.com/heroku/heroku-buildpack-scala.git#no-s3pository'
 