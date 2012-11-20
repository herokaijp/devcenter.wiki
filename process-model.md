Unixのプロセスモデルとは、サーバーサイドのプログラムを実行するためのシンプルでパワフルな抽象化されたものと言えます。プロセスモデルをwebアプリケーションに当てはめてみると、ワークロードを分散し、時間が掛かる処理のスケールアップを考えるのに、ユニークな方法を提供してくれます。Herokuの[Cedar](cedar) stackにおいても、web、worker、その他全種類のプロセスへプロセスモデルを使用しています。

基礎
--------------------

プロセスモデルの基礎を学ぶのに、シンプルな実例を使って始めてみましょう。Unix界隈で良く知られたmemcachedというデーモンを使ってみます。

ダウンロードし、コンパイルして下さい。:

    :::term
    $ wget http://memcached.googlecode.com/files/memcached-1.4.5.tar.gz
    $ tar xzf memcached-1.4.5.tar.gz 
    $ cd memcached-1.4.5
    $ ./configure
    $ make

プログラムを実行して下さい。:

    :::term
    $ ./memcached -vv
    ...
    <17 server listening (auto-negotiate)
    <18 send buffer was 9216, now 3728270

この実行されたプログラムが**プロセス**と呼ばれます。

ローカルの開発環境では、ターミナル上での手動実行で問題無しですが、Heroku上では、本番環境のデプロイ時、memcachedが**managed（管理された）**プロセスとなっていることを期待します。managedプロセスは、OSの起動時、自動的に実行されるべきです。また、いかなる理由にせよ、プロセスがクラッシュしたり、強制終了した場合は、再起動されるべきです。

一般的なサーバーベースのデプロイでは、OSが**プロセスマネージャー**を提供します。OS Xでは、[launchd](http://launchd.macosforge.org/)がビルトインされています。Ubuntuでは、[Upstart](http://upstart.ubuntu.com/)がビルトインされています。Herokuでは、[dyno manifold](dynos#the_dyno_manifold)が各サービス毎に分散されたプロセスマネージャを提供します。

ここまでで、プロセスモデルのベースラインを築くことが出来ました。この仕組みをより新しいやり方へ動作するよう組み入れてみましょう。：webアプリケーションへの実装です。

Unixのプロセスモデルをwebアプリケーションへマッピングする
------------------------------------------

memcachedのようなサーバーのデーモンは、単一のエントリーポイントを管理しています。要するに、デーモンを呼び出すのに1つだけのコマンドが存在することとなります。一方で、webアプリケーションでは、2つ以上のエントリーポイントが存在することが常です。これらのエントリーポイントを**プロセスタイプ**と呼んでいます。

基本的なRailsのアプリケーションでは、2つのプロセスタイプを管理することとなるでしょう。:1つは、Rack互換のwebプロセス（Webrick、 Mongrel、 Thinと言った）、そして2つ目は、キューイングライブラリ（Delayed JobやResqueと言った）を使用するworkerプロセスです。例を挙げます。:

<table>
  <tr><th>プロセスタイプ</th><th>コマンド</th></tr>
  <tr><td>web</td><td>bundle exec rails server</td></tr>
  <tr><td>worker</td><td>bundle exec rake jobs:work</td></tr>
</table>

基本的なDjangoのアプリケーションもRailsと驚くほど似ています。: webプロセスは、`manage.py`の管理ツールで実行されます。そしてバックグラウンドジョブは、Celeryを経由して実行されます。

<table>
  <tr><th>プロセスタイプ</th><th>コマンド</th></tr>
  <tr><td>web</td><td>python manage.py runserver</td></tr>
  <tr><td>worker</td><td>celeryd --loglevel=INFO</td></tr>
</table>

プロセスタイプは、それぞれのアプリケーション毎に異なります。例えば、Delayed Jobの替わりにResqueを使用するアプリケーションもあるでしょうし、複数のworkerを管理するアプリケーションもあるでしょう。それぞれのアプリケーション毎に使用しているプロセスタイプを宣言する必要があるのです。

`Procfile`は、プロセスタイプを宣言するためのフォーマットを提供します。そして、Foremanは、これらのプロセスを開発環境で実行することを簡単にしてくれるツールです。詳細は、[Procfileのドキュメント](procfile)を読んで下さい。

プロセスタイプ 対 プロセス
--------------------------

スケールアップするためには、プロセスタイプとプロセスの関連性について、しっかりと把握しておきたいでしょう。

**プロセスタイプ**とは、1つ以上の**プロセス**がインスタンスを生成する際、元となるプロトタイプのことです。このことは、オブジェクト指向のプログラミング言語において、1つ以上の**オブジェクト**のインスタンスを生成する際、**クラス**がプロトタイプとなることと似ています。

プロセス（縦軸）とプロセスタイプ（横軸）の関係が視覚的に分かるものを提示します。:

<img src="https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/25-typus_preview.jpg" style="">

縦軸上にあるプロセスは、**スケール**となります。プロセスタイプによりハンドルされるworkへ並列処理数をスケールアップする必要がある場合、この値を増やします。Herokuで、これを行うには、`scale`コマンドを実行します。:

    :::term
    $ heroku ps:scale web=2 worker=4 clock=1
    Scaling web processes... done, now running 2
    Scaling worker processes... done, now running 4
    Scaling clock processes... done, now running 1

横軸上にあるプロセスタイプは、**ワークロードの種類**となります。それぞれのプロセスタイプが、ある特定のworkにおいて専従することとなります。

例えば、あるアプリケーションが2つのworkerを管理していた場合、1つは緊急を要するジョブで、もう1つは長時間の実行を要するジョブだったとします。ジョブを専門のworkerへ細分化することにより、緊急を要するジョブには、より早いレスポンスを得ることが出来ますし、計算で使用するリソースをどのように使うかをより細かくコントロールすることが可能となります。[キューイング](background-jobs-queueing)システムは、workerプロセスへジョブを分配するのに使われます。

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

