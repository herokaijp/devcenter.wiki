Celedon Cedar is Heroku's most recent [runtime stack](stack) and is a flexible, polyglot environment with robust introspection and erosion-resistance capabilities. It embodies the [Twelve-factor app](http://www.12factor.net) methodology of building, deploying and managing modern web applications.

Celedon Cedar は Herokuの最新の (ランタイム スタック)[wiki/stack]です。堅牢なイントロスペクションとエロージョン抵抗機能を備えた、柔軟で多言語環境です。それは展開とモダンなWebアプリケーションにおけるビルド、デプロイ、管理の方法論である[12factor](http://www.12factor.net)を体現しています。

## Using Cedar(Cedarを使う)

To create an app on the Cedar stack, use the `--stack` (or `-s`) flag from the [Heroku command line](using-the-cli):

Cedar スタックでアプリケーションを作成するためには```--stack```または```-s```オプションを付けて[Heroku コマンドライン](wiki/using-the-cli)から以下の様に実行します。

    :::term
    $ heroku create --stack cedar

Make sure you're running version 2.1.0 or higher of the command-line tool which can be installed via the [Heroku toolbelt](https://toolbelt.heroku.com/).

なおHeroku コマンドラインツールのバージョンが```2.1.0```以降であることを確認して下さい。[Heroku toolbelt](https://toolbelt.heroku.com/)を利用している場合には以下のように```heroku update```コマンドでバージョンを上げることが可能です。

    :::term
    $ heroku --version
    2.0.1
    $ heroku update
    -----> Updating to latest client... done
    $ heroku --version
    2.21.2

## Polyglot platform

Cedar is a [polyglot platform](http://blog.heroku.com/archives/2011/8/3/polyglot_platform/) with native support for many of today's most popular and productive languages and frameworks including:

Cedar スタックでは人気の生産性が高いプログラミング言語やフレームワークを含む[多様性のあるプラットフォーム](http://blog.heroku.com/archives/2011/8/3/polyglot_platform/)
です。

<table>
  <tr>
    <th colspan="2">ここから始めましょう...</th>
  </tr>
  <tr>
    <td style="text-align: left; width: 50%;"><a href="http://devcenter.heroku.com/articles/clojure">Clojure</a></td>
    <td style="text-align: left"><a href="http://devcenter.heroku.com/articles/facebook">Facebook</a></td>	
  </tr>
  <tr>
    <td style="text-align: left"><a href="http://devcenter.heroku.com/articles/java">Java</a>, <a href="http://devcenter.heroku.com/articles/spring-mvc-hibernate">Spring</a> or <a href="http://devcenter.heroku.com/articles/play">Play</a></td>
    <td style="text-align: left"><a href="http://devcenter.heroku.com/articles/nodejs">Node.js</a></td>
  </tr>
  <tr>
    <td style="text-align: left"><a href="http://devcenter.heroku.com/articles/python">Python</a> or <a href="http://devcenter.heroku.com/articles/django">Django</a></td>
    <td style="text-align: left"><a href="http://devcenter.heroku.com/articles/ruby">Ruby</a> or <a href="http://devcenter.heroku.com/articles/rails3">Rails</a></td>
  </tr>
  <tr>
    <td style="text-align: left"><a href="http://devcenter.heroku.com/articles/scala">Scala</a></td>
    <td></td>
  </tr>
</table>

Polyglot support at the platform level lets development teams effectively utilize many languages across - and within - projects and ensures the right tool for the job. On Cedar, language choice and deployment infrastructure are orthogonal.

The foundation of Cedar's unified multi-language support is the new process model which provides a consistent interface for running and managing apps.


プラットフォームレベルでの多言語のサポートにより、プロジェクトや仕事のための適切なツールを確実に選択することを含め、開発チームが効果的に多くの言語を利用出来るようになります。Cederでは言語とインフラが直交しています。

Cedarの統一された多言語サポートの基盤は、アプリケーションを実行および管理するための一貫したインタフェースを提供し、新しいプロセスモデルです。


## プロセスモデル

Cedar introduces a new way to think about scaling your app: [the process model](process-model). The process model is a generalized approach to managing processes across a distributed environment. It allows you to specify a custom list of process types in a [Procfile](procfile) and provides for very granular management of an application's components.

Cedar スタックは、[プロセス モデル](wiki/process-model)という、アプリケーションをスケーリングする新たな方法を導入します。プロセスモデルは、分散化された環境を横断したプロセスを管理するための総合的なアプローチです。[Procfile](wiki/procfile)にカスタムプロセスタイプを記述して、各プロセスを特定することが出来ます。そして、細かい粒度でアプリケーションのコンポーネントを管理することが出来ます。

    :::ruby
    web:     node web.js
    worker:  node worker.js
    reports: node report.js

The process model enables the thousands of unique [process formations](http://blog.heroku.com/archives/2011/6/20/the_new_heroku_1_process_model_procfile/) across the [dyno manifold](dyno-manifold) while giving application developers the flexibility to use the frameworks and libraries of their choice.

プロセスモデルは、何千ものをユニークな[プロセスの形成](http://blog.heroku.com/archives/2011/6/20/the_new_heroku_1_process_model_procfile/)可能にし、アプリケーション開発者に、彼らのフレームワークやライブラリの選択を柔軟なものにしてくれます。


### Management granularity

The process model also allows applications with logical components to manage and [scale at a very granular level]scaling). For instance, to dial-down HTTP processing while increasing background job concurrency, apply the `heroku ps:scale` command against your application's unique process model.

    :::term
    $ heroku ps:scale web-1 worker+2 reports=1
    Scaling web processes... done, now running 3
    Scaling worker processes... done, now running 5
    Scaling reports processes... done, now running 1

## One-off processes

Cedar's flexibility is most evident with the `heroku run` command which lets you execute any command against your application. Many languages support a [REPL](http://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop) which gives you a console with which to interact with your application. Use `heroku run` to establish an interactive session with a remote REPL for a Clojure app.

Cedar の柔軟さは、あなたのアプリケーションに対してどんなコマンドでも実行できる `heroku run` コマンドでも明らかです。多くの言語は、コンソールでアプリケーションと対話するための [REPL](http://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop) をサポートしています。`heroku run` を使うと、 Clojure アプリケーション用のリモート REPL 対話セッションを確立できます。

    :::term
    $ heroku run "lein repl"
    Running lein repl attached to terminal... up, run.1
    Clojure 1.3.0
    user=>

[One-off processes](oneoff-admin-ps), such as rake tasks for Ruby applications, can also be executed against their remote environment on Heroku.

Ruby アプリケーションの rake タスクのような [ワンオフプロセス](oneoff-admin-ps) も、同様に Heroku のリモート環境に対して実行できます。

    :::term
    $ heroku run rake db:migrate
    Running `rake db:migrate` attached to terminal... up, ps.1
    (in /app)
    Migrating to CreateWidgets (20110204210157)
    ==  CreateWidgets: migrating ==================================================
    -- create_table(:widgets)
       -> 0.0120s
    ==  CreateWidgets: migrated (0.0121s) =========================================

## Visibility

Deployment platforms can appear to be black-boxes in their management and automation of application runtimes. Heroku Cedar provides several tools to give application developers [complete insight](http://blog.heroku.com/archives/2011/6/24/the_new_heroku_3_visibility_introspection/) into their applications.

### Process formation

The [`heroku ps` command](ps) lists all processes running for an application and clearly identifies the state of each individual process.

    :::term
    $ heroku ps
    Process       State               Command
    ------------  ------------------ ------------------------------------
    web.1         up for 8h           bundle exec thin start -p $PORT -e production
    web.2         up for 3m           bundle exec thin start -p $PORT -e production
    worker.1      up for 1m           bundle exec stalk worker.rb

### Logging

[Aggregated logs](logging) for all components in the application stack, including components managed by Heroku such as the HTTP router, are available in a single stream with `heroku logs`.

<div class="callout" markdown="1">
The `-t` flag keeps the log stream open so new entries are automatically displayed, much like the Unix `tail` command.
</div>

    :::term
    $ heroku logs -t
    2012-03-16T14:02:57+00:00 heroku[router]: GET devcenter.heroku.com/articles/git dyno=web.3 queue=0 wait=0ms service=44ms status=200 bytes=32839
    2012-03-16T14:02:57+00:00 app[worker.1]: [Worker(host:278fa1bc-d6aa-4409-bffd-0032dd0093b5 pid:1)] Article#reindex_without_delay completed after 0.1200
    2012-03-16T14:02:57+00:00 app[worker.1]: [Worker(host:278fa1bc-d6aa-4409-bffd-0032dd0093b5 pid:1)] 1 job processed at 11.3892 j/s, 0 failed ...
    2012-03-16T14:03:00+00:00 heroku[router]: GET devcenter.heroku.com/images/dev-center/aside_accordion_indicator_open.png dyno=web.1 queue=0 wait=0ms service=2ms status=200 bytes=369
    2012-03-16T14:03:05+00:00 app[web.3]: Started GET "/articles/git" for 213.144.5.2 at 2012-03-16 14:03:05 +0000
    2012-03-16T14:03:05+00:00 app[web.3]:   Processing by ArticlesController#show as HTML
    2012-03-16T14:03:05+00:00 app[web.3]:   Parameters: {"id"=>"git"}
    2012-03-16T14:03:05+00:00 app[web.3]: Read fragment views/devcenter.heroku.com/articles/git (3.6ms)

<div class="callout" markdown="1">
Additionally, [several add-on providers](https://devcenter.heroku.com/articles?q=loggly+OR+papertrail+OR+logentries+OR+%22progstr+logger%22+OR+sentry+OR+%22treasure+data%22) provide retention, indexing and visualization capabilities of log data.
</div>

Here we see the router receiving a request and passing it to the backend `web.3` process while the `worker.1` process indexes an article for search. Router logs, database queries and application output is all coalesced into a singled event stream for full visibility into your application's execution.

Component and process-level introspection is also available to quickly zero-in on problematic processes and filter out irrelevant activity.

    :::term
    $ heroku logs --ps worker.1 -t
    2012-03-16T14:16:58+00:00 app[worker.1]: [Worker(host:278fa1bc-d6aa-4409-bffd-0032dd0093b5 pid:1)] Article#reindex_without_delay completed after 0.0645
    2012-03-16T14:16:58+00:00 app[worker.1]: [Worker(host:278fa1bc-d6aa-4409-bffd-0032dd0093b5 pid:1)] Article#record_view_without_delay completed after 0.0388
    2012-03-16T14:16:58+00:00 app[worker.1]: [Worker(host:278fa1bc-d6aa-4409-bffd-0032dd0093b5 pid:1)] 10 jobs processed at 11.6378 j/s, 0 failed ...

### Release management

All application deployments and configuration changes are captured and logged by Heroku and are [made available with `heroku releases`](releases).

    :::term
    $ heroku releases
    Rel   Change                          By                    When
    ----  ----------------------          ----------            ----------
    v52   Config add AWS_S3_KEY           jim@example.com       5 minutes ago            
    v51   Deploy de63889                  stephan@example.com   7 minutes ago
    v50   Deploy 7c35f77                  stephan@example.com   3 hours ago

[Releases](releases) ensures that an application's lifecycle is captured in an accountable and actionable format with the ability to undo errant modifications with `heroku releases:rollback`.

## Advanced HTTP capabilities

On Cedar, an app named `foo` will have the default hostname of `foo.herokuapp.com`.

The `herokuapp.com` domain routes to a modern [HTTP stack](http-routing) which offers a direct routing path to your web processes.  This allows for advanced HTTP uses such as [chunked responses](http://en.wikipedia.org/wiki/Chunked_transfer_encoding), [long polling](http://en.wikipedia.org/wiki/Push_technology#Long_polling), and using an async webserver to handle multiple responses from a single web process.

Cedar does not include a reverse proxy cache such as Varnish, preferring to empower developers to choose the CDN solution that best serves their needs.

## Migrating to Cedar

Migrating from Bamboo to Cedar allows an application to take advantage of a much more flexible and powerful stack. Because the significant architectural differences, migrating to Cedar is a largely manual process.

Instructions for migrating to Cedar can be [found here](cedar-migration).