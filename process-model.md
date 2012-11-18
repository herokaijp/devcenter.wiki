The unix process model is a simple and powerful abstraction for running server-side programs.  Applied to web apps, the process model gives us a unique way to think about dividing our workloads and scaling up over time.  The Heroku [Cedar](cedar) stack uses the process model for web, worker and all other types of processes.

Unixのプロセスモデルは、サーバーサイドのプログラムを実行するためのシンプルでパワフルな抽象化されたものです。プロセスモデルは、webアプリケーションにも適用され、ワークロードを分散し、規定以上に時間の掛かる処理をスケールアップすることを考えるのに、ユニークな方法を提供してくれます。Herokuの[Cedar](cedar) stackにおいても、web、worker、その他全てのプロセスタイプへプロセスモデルを使用しています。


Basics
基礎
--------------------

Let's begin with a simple illustration of the basics of the process model, using a well-known unix daemon: memcached.

プロセスモデルの基礎を学ぶのに、シンプルな実例を使って始めてみましょう。Unix界隈で良く知られたmemcachedというデーモンを使ってみます。


Download and compile it:
ダウンロードし、コンパイルして下さい。:

    :::term
    $ wget http://memcached.googlecode.com/files/memcached-1.4.5.tar.gz
    $ tar xzf memcached-1.4.5.tar.gz 
    $ cd memcached-1.4.5
    $ ./configure
    $ make

Run the program:
プログラムを実行して下さい。:

    :::term
    $ ./memcached -vv
    ...
    <17 server listening (auto-negotiate)
    <18 send buffer was 9216, now 3728270

This running program is called a **process**.
この実行されたプログラムが**プロセス**と呼ばれます。

Running manually in a terminal is fine for local development, but in a production deployment we want memcached to be a **managed** process.  A managed process should run automatically when the operating system starts up, and should be restarted if the process crashes or dies for any reason.

ローカルの開発環境では、ターミナル上での手動実行で問題無しですが、本番環境のデプロイ時、Herokuでは、memcachedが**managed**プロセスとなっていることを要望します。managedプロセスは、OSの起動時、自動的に実行されるべきです。また、いかなる理由にせよ、プロセスがクラッシュしたり、強制終了した場合は、再起動されるべきです。

In traditional server-based deployments, the OS provides a **process manager**.  On OS X, [launchd](http://launchd.macosforge.org/) is the built-in process manager; on Ubuntu, [Upstart](http://upstart.ubuntu.com/) the built-in process manager.  On Heroku, the [dyno manifold](dynos#the_dyno_manifold) provides a distributed process manager.

一般的なサーバーベースのデプロイでは、OSが**プロセスマネージャ**を提供します。OS Xでは、[launchd](http://launchd.macosforge.org/)がビルトインされています。Ubuntuでは、[Upstart](http://upstart.ubuntu.com/)がビルトインされています。Herokuでは、[dyno manifold](dynos#the_dyno_manifold)が各サービスへ分散されたプロセスマネージャを提供します。

Now that we've established a baseline for the process model, we can put its principles to work in more novel way: running a web app.

ここまでで、プロセスモデルのベースラインを築くことが出来ました。この仕組みをより新しいやり方へ動作するよう投入してみましょう。：webアプリケーションへの実装です。

Mapping the Unix process model to web apps
Unixのプロセスモデルをwebアプリケーションへマッピングする
------------------------------------------

A server daemon like memcached has a single entry point, meaning there's only one command you run to invoke it.  Web apps, on the other hand, typically have two or more entry points.  Each of these entry points can be called a **process type**.

memcachedのようなサーバーのデーモンは、単一のエントリポイントを管理しています。要するに、デーモンを呼び出すのに1つだけのコマンドが存在することとなります。一方で、webアプリケーションでは、2つ以上のエントリーポイントが存在するのことが常です。これらのエントリーポイントを**プロセスタイプ**と呼んでいます。


A basic Rails app will typically have two process types: a Rack-compatible web process (such as Webrick, Mongrel, or Thin), and a worker process using a queueing library (such as Delayed Job or Resque).  For example:

基本的なRailsのアプリケーションでは、2つのプロセスタイプを管理することとなるでしょう。:1つは、Rack互換のwebプロセス（Webrick、 Mongrel、 Thinと言った）、そして2つ目は、キューイングライブラリ（Delayed JobやResqueと言った）を使用するworkerプロセスです。例を挙げます:

<table>
  <tr><th>プロセスタイプ</th><th>コマンド</th></tr>
  <tr><td>web</td><td>bundle exec rails server</td></tr>
  <tr><td>worker</td><td>bundle exec rake jobs:work</td></tr>
</table>

A basic Django app looks strikingly similar: a web process can be run with the `manage.py` admin tool; and background jobs via Celery.

基本的なDjangoのアプリケーションもRailsと驚くほど似ています。: webプロセスは、`manage.py`の管理ツールで実行されます。そしてバックグラウンドジョブは、Celeryを経由して実行されます。

<table>
  <tr><th>プロセスタイプ</th><th>コマンド</th></tr>
  <tr><td>web</td><td>python manage.py runserver</td></tr>
  <tr><td>worker</td><td>celeryd --loglevel=INFO</td></tr>
</table>

Process types differ for each app.  For example, some Rails apps use Resque instead of Delayed Job, or have multiple types of workers.  Every app needs to declare its own process types.

プロセスタイプは、それぞれのアプリケーション毎に異なります。例えば、Delayed Jobの替わりにResqueを使用するアプリケーションもあるでしょうし、複数のworkerを管理するアプリケーションもあるでしょう。それぞれのアプリケーション毎に使用しているプロセスタイプを宣言する必要があるのです。

`Procfile` offers a format for declaring your process types, and Foreman is a tool that makes it easy to run those processes in your development environment.  Read [the Procfile documentation](procfile) for details.
`Procfile`は、プロセスタイプを宣言するためのフォーマットを提供します。そして、Foremanは、これらのプロセスを開発環境で実行することを簡単にしてくれるツールです。詳細は、[Procfileのドキュメント](procfile)を読んで下さい。

Process types vs processes
プロセスタイプ 対 プロセス
--------------------------

To scale up, we'll want full grasp of the relationship between process types and processes.
スケールアップするためには、プロセスタイプとプロセス間の関連性について、しっかりと把握しておきたいでしょう。

A **process type** is the prototype from which one or more **processes** are instantiated.  This is similar to the way a **class** is the prototype from which one or more **objects** are instantiated in object-oriented programming.

**プロセスタイプ**とは、1つ以上の**プロセス**がインスタンスを生成する際、元となるプロトタイプのことです。
このことは、オブジェクト指向のプログラミング言語において、1つ以上の**オブジェクト**のインスタンスを生成する際、**クラス**がプロトタイプとなることと似ています。


Here's a visual aid showing the relationship between processes (on the vertical axis) and process types (on the horizontal axis):

プロセス（縦軸）とプロセスタイプ（横軸）の関係が視覚的に分かるものを提示します。:

<img src="https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/25-typus_preview.jpg" style="">

Processes, on the vertical axis, are **scale**.  You increase this direction when you need to scale up your concurrency for the type of work handled by that process type.  On Heroku, you do this with the `scale` command:

縦軸上にあるプロセスは、**スケール**となります。プロセスタイプによってハンドルされるワークのタイプ並列処理をスケールアップする必要がある場合に、この値を増やします。Herokuでは、このことをするには、`scale`コマンドを実行します。:

    :::term
    $ heroku ps:scale web=2 worker=4 clock=1
    Scaling web processes... done, now running 2
    Scaling worker processes... done, now running 4
    Scaling clock processes... done, now running 1

Process types, on the horizontal axis, are **workload diversity**.  Each process type specializes in a certain type of work.
横軸上にあるプロセスタイプは、**ワークロードの種類**となります。それぞれのプロセスタイプが、ある特定のワークにおいて専門となります。

For example, some apps have two types of workers, one for urgent jobs and another for long-running jobs.  By subdividing into more specialized workers, you can get better responsiveness on your urgent jobs and more granular control over how to spend your compute resources.  A [queueing](background-jobs-queueing) system can be used to distribute jobs to the worker processes.

例えば、あるアプリケーションが2つのworkerを管理していた場合、1つは緊急を要するジョブで、もう1つは長時間の実行を要するジョブだったとします。ジョブを専門のworkerへ細分化することにより、緊急を要するジョブには、より早いレスポンスを得ることが出来ますし、計算で使用するリソースをどのように使うかをより細かくコントロールすることが可能となります。[キューイング](background-jobs-queueing)システムは、workerプロセスへジョブを分配するのに使われます。

Scheduling processes
プロセスのスケジュール化
--------------------

Scheduling work at a certain time of day, or time intervals, much like `cron` does, can be achieved with a tool like the [Heroku Scheduler](scheduler) add-on or by using a [specialized job-scheduling process type](scheduled-jobs-custom-clock-processes).

スケジュール化されたworkは、ある特定の日付や、時間間隔、`cron`が実行するのに非常に似たもの、[Heroku Scheduler](scheduler)アドオンのようなツール、または[特別なジョブスケジューリングのプロセスタイプ](scheduled-jobs-custom-clock-processes)を使うことで実現させることが出来ます。


One-off admin processes
1度限りのアドミンプロセス
-----------------------

The set of processes run on the [dyno manifold](dynos#the_dyno_manifold) via `heroku ps:scale` are known as the [process formation](scaling) - for example, web=2 worker=4 clock=1.  In addition to these processes, which run continually, the process model also allows for one-off processes to handle administrative tasks, such as database migrations and console sessions.

プロセス群は、`heroku ps:scale`コマンドを経由して[dyno manifold](dynos#the_dyno_manifold)上で実行されます。は、[process formation](scaling)として知られています。- 例：web=2 worker=4 clock=1
継続的に実行されるこれらのプロセスに加えて、プロセスモデルは、データベースのマイグレーションやコンソールのセッションと言った管理者権限のタスクをハンドルするために、1度限りのプロセスを実行することも許可しています。

[Read more about one-off admin processes.](oneoff-admin-ps)
1度限りのアドミンプロセスに関しては、[こちら](oneoff-admin-ps)をお読み下さい。

Output streams as logs
ストリームをログとしてアウトプットする
----------------------

All processes run under the process model should send their logs to `STDOUT`.  Locally, output streams from your processes are displayed by Foreman in your terminal.  On Heroku, output streams from your processes running across the dyno manifold are collected together by [Logplex](logging) for easy viewing with the `heroku logs` command.

プロセスモデル配下で実行される全てのプロセスは、ログを`STDOUT`へ送るべきです。ローカル上では、プロセスのアウトプットストリームは、Foremanによりターミナルの画面に表示されます。Herokuでは、`heroku logs`コマンドで簡単に参照可能な[Logplex](logging)を使い、dyno manifoldを経由して実行されるプロセスからのアウトプットストリームを収集します。

