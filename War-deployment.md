<div class="deprecated" markdown="1">
この記事はJavaパッケージ用のHerokuエンタープライズにおけるアプリケーションにのみ適応されます。
</div>

[Gitでのデプロイ](git)に加えて、Herokuは[Eclipse](#eclipse)か[コマンドライン](#command-line)の両方からWarファイルとしてのJavaのウェブアプリケーションのデプロイをサポートしています。これらの方法でデプロイした場合、WARファイルは自動的に[Tomcat 7 のウェブアプリケーションコンテナ](http://tomcat.apache.org/)に置かれ、Herokuアプリケーションとしてデプロイされます。WARのデプロイはGitのデプロイ同様、[slugサイズの制限](https://devcenter.heroku.com/articles/limits#slug-size)を受けます。
<!-- In addition to [deploying with Git](git), Heroku also supports deploying Java web applications as WAR files from either [Eclipse](#eclipse) or the [command line](#command-line). When deploying with these methods, the WAR file is automatically placed in a [Tomcat 7 web application container](http://tomcat.apache.org/) and deployed as a Heroku application. WAR deployments are subject to the same [slug size limits](https://devcenter.heroku.com/articles/limits#slug-size) as Git-based deployments. -->

##Eclipse

### 設定

[Getting Started with Heroku and Eclipse](getting-started-with-heroku-eclipse)を確認し、Eclopse用のHerokuプラグインをインストールし設定してください。
<!-- See [Getting Started with Heroku and Eclipse](getting-started-with-heroku-eclipse) to install and configure the Heroku Plugin for Eclipse. -->

### 使い方

1. デプロイするためのWARファイルを作成してください。WARファイルを生成するならどんな方法も使えます。Maven, Antを使用したり、またはEclipseから直接書き出す事もできます。必要な事は、WARファイルが標準的なJavaウェブアプリケーションであり、標準的なWebアプリケーションの構造や習慣に従っていることだけです。Eclipseでは、WARファイルを生成するために一般的に２つの方法があり、プロジェクトのタイプによって変わってきます : 

   - *動的なWebプロジェクト:* プロジェクトを右クリック | **Export** | **WAR File**. 書き出す場所の入力が求められます。

   - *Maven WAR プロジェクト:* プロジェクトを右クリック | **Maven build...** | Goals: `package` | **Run**. WARファイルはプロジェクトの`target`ディレクトリに作成されます。 

2. **My Heroku Apps**画面の中の対象のアプリケーションを右クリックします。

3. **Deploy...** をクリックします。
![Deploy context menu](https://template-app-instructions-screenshots.s3.amazonaws.com/eclipse/deploy-app-context-menu.png) 

4. ステップ１で作ったWARファイルを選んでデプロイします。
![Selecting deployment artifact](https://template-app-instructions-screenshots.s3.amazonaws.com/eclipse/deploy-app-select-file.png) 

5. WARファイルはアップロードされ、Herokuへデプロイされます。
![Deployment in progress](https://template-app-instructions-screenshots.s3.amazonaws.com/eclipse/deploy-app-progress.png)

## コマンドライン

### 設定
1. [Heroku Toolbelt](https://toolbelt.heroku.com/)をインストールします。 
2. `heroku-deploy`コマンドラインプラグインをインストールします。

        :::term
        $ heroku plugins:install https://github.com/heroku/heroku-deploy

### 使い方

1. デプロイするためのWARファイルを作成してください。WARファイルを生成するならどんな方法も使えます。Maven, Antを使用したり、またはあなたの統合開発環境からシンプルにWARファイルから直接書き出す事もできます。必要な事は、WARファイルが標準的なJavaウェブアプリケーションであり、標準的なWebアプリケーションの構造や習慣に従っていることだけです。たとえば、もしアプリケーションが`war`パッケージのMavenのプロジェクトであれば、`mvn package`が`target`ディレクトリ内にWARファイルを生成してくれます。

2. WARファイルのデプロイ

        :::term
        $ heroku deploy:war --war <path_to_war_file> --app <app_name> 

  もしあなたがアプリケーションディレクトリ内にいる場合、`--app`は省略可能です : 

        :::term
        $ heroku deploy:war --war <path_to_war_file>

## 更なるオプション

WARファイルはあなたのアプリケーションをTomcat7と共にデプロイされる時に[Webapp Runner](https://github.com/jsimone/webapp-runner)を使用します。Webapp Runner はセッション管理などの進んだオプションが設定されるようにします。デプロイされたWARファイルの為にWebapp Runnerを設定するため、あなたのアプリケーションの`WEBAPP_RUNNER_OPTS`[設定変数](config-vars)の値を設定してください。すると起動時にWebappRunnerへと渡されます。例えば、Memcachedのセッションストアの設定をするために、`WEBAPP_RUNNER_OPTS`に`--session-store memcache`を設定します。
<!-- WAR files are deployed to your application with Tomcat 7 using [Webapp Runner](https://github.com/jsimone/webapp-runner). Webapp Runner allows advanced options, such as session management, to be configured. To configure Webapp Runner for deployed WAR files, set the value of the `WEBAPP_RUNNER_OPTS` [config var](config-vars) on your app, and it will be passed to Webapp Runner on start up. For example, to configure a Memcached session store, set `WEBAPP_RUNNER_OPTS` to `--session-store memcache`. -->

Eclipseの中では、設定変数は**My Heroku Application** | **App Info** | **Environment Variables** でアプリケーション名を右クリックすると設定する事が出来ます。
<!-- In Eclipse, config vars can be set by right-clicking on the app name in the **My Heroku Application** | **App Info** | **Environment Variables**. -->

コマンドラインでは、以下を実行してください : 
<!-- On the command line, run the following: -->

    :::term
    $ heroku config:set WEBAPP_RUNNER_OPTS="--session-store memcache"

[Webapp Runner ドキュメント](https://github.com/jsimone/webapp-runner#readme) と どのオプションが利用可能であるかについての詳細な[パラメータ名](https://github.com/jsimone/webapp-runner/blob/master/src/main/java/webapp/runner/launch/CommandLineParams.java)について確認してみてください。
<!-- See the [Webapp Runner documentation](https://github.com/jsimone/webapp-runner#readme) and [parameter names](https://github.com/jsimone/webapp-runner/blob/master/src/main/java/webapp/runner/launch/CommandLineParams.java) for details about what options are available. -->