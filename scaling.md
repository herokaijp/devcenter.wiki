[プロセスモデル](process-model)（[Procfile](procfile)を経由する）を使用するアプリケーションは、コマンドライン、またはAPIから即座にスケールアップ・スケールダウンすることが可能です。それぞれのアプリケーションは、[dyno manifold](dynos#the_dyno_manifold)上で実行されている1組のプロセス群を所有しています。dyno manifoldは、プロセスを編成する機能として知られています。

スケーリング
-------

<p class="callout" markdown="1">
dynoは、<a href=how-much-does-a-dyno-cost>時間に比例した決済</a>が行われます。
そのため、異なる設定を試してみたいのであれば、そうすることは可能ですが、実際の使用時間により請求されることとなります。
覚えておいて下さい。正しい数のdynoとworkerをアプリケーションに割り当てるのは、あなた自身の責任です。
</p>

一般的に、webアプリケーションは、少なくともwebとworkerのプロセスタイプを使うことでしょう。それぞれのプロセスを実行する[dyno](dynos)の数を調整することで、どちらか一方の同時実行レベルを調整することが可能となります。`ps:scale`コマンドを使用します。:

    :::term
    $ heroku ps:scale web=2
    Scaling web processes... done, now running 2

もしくは、一度に両方設定することも可能です。:

    :::term
    $ heroku ps:scale web=2 worker=1
    Scaling web processes... done, now running 2
    Scaling worker processes... done, now running 1

dynoの量をスケールするには、実際の数を入力することでも可能ですし、現在のdynoの量からインクリメントすることも可能です。

    :::term
    $ heroku ps:scale web+2
    Scaling web processes... done, now running 4

もし、特定のプロセスタイプを観世に停止したい場合は、シンプルに&nbsp;`0`までスケールして下さい。:

    :::term
    $ heroku ps:scale worker=0
    Scaling worker processes... done, now running 0

プロセスの編成
-----------------

*プロセスの編成*という言葉は、ある期間におけるアプリケーションのプロセスのレイアウトを指しています。シンプルなアプリケーションのデフォルト編成は、単一のwebプロセスのみとなるでしょう。一方、より多くを要求するアプリケーションは、web、worker、clock等のプロセスタイプから構成されるでしょう。上記の例の場合、編成は、初回時に2つのwebプロセスへと変更され、その後、2つのwebプロセスと1つのworkerへと変更されています。

<div class="callout" markdown="1">The scale command affects only process types named in the command.  For example, if the app already has a process formation of two web processes, and you run `heroku ps:scale worker=2`, you will now have a total of four processes (two web, two worker).</div>

Introspection
-------------

Any changes to the process formation are logged:

    :::term
    $ heroku logs | grep Scale
    2011-05-30T22:19:43+00:00 heroku[api]: Scale to web=2, worker=1 by adam@example.com

Note that the logged message includes the full process formation, not just processes mentioned in the scale command.

The current process formation can always been seen via the [ps](ps) command:

    :::term
    $ heroku ps
    === web: `bundle exec thin start -p $PORT -e production`
    web.1: up for 8h
    web.2: up for 3m

    === worker: `bundle exec stalk worker.rb`

Understanding concurrency
-------------------------

<div class="callout" markdown="1">Singleton process types, such as [clock/scheduler process](scheduled-jobs-custom-clock-processes) type or a process type to consume the Twitter streaming API, should never be scaled beyond a single process.  They can't benefit from additional concurrency and in fact they will create duplicate records or events in your system as they both try to do the same work.</div>

Scaling up a given process type gives you more concurrency for the type of work handled by that process type.  For example, adding more web dynos allows you to handle more concurrent HTTP requests, and therefore higher volumes of traffic.  Adding more worker dynos will let you process more jobs in parallel, and therefore higher volumes of jobs.

There are circumstances where creating more dynos to run your web, worker, or other process types won't help.  One of these is bottlenecks on backing services, most commonly the database.  If your database is a bottleneck, adding more dynos may actually make the problem worse.  Instead, optimize your database queries, upgrade to a larger database, use caching to reduce load on the database, or switch to a sharded or read-slave database configuration.

Another circumstance where increased concurrency won't help is long requests or jobs.  For example, a slow HTTP request such as a report with a database query that takes 30 seconds, or a job to email out your newsletter to 20k subscribers.  Concurrency gives you horizontal scale, which means it applies to work that can be subdivided - not large, monolithic work blocks.

The solution to the slow report might be to move the report calculation into the [background](background-jobs-queueing) and cache the results in memcache for later display.  For the long job, the answer is the subdivide the work - create a single job which fans out by putting 20k jobs (one for each newsletter to be sent) onto the queue.  A single worker can consume all these jobs in sequence, or you can scale up to multiple workers to consume these jobs more quickly.  The more workers you add, the more quickly the entire batch will finish.