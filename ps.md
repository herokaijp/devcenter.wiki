Heroku runs and manages your application's web, worker, and other types of processes, within [dynos](dynos) distributed across the [dyno manifold](dynos#the_dyno_manifold).

Herokuは、アプリケーションのweb、worker、その他のプロセスを実行し、管理しています。 [dyno manifold](dynos#the_dyno_manifold)を経由し配信される[dyno](dynos)の範囲内で。

For information on starting and stopping dynos, and scaling up and down, see [Scaling Your Process Formation](/articles/scaling).

dynoを起動する、停止する、スケールアップとダウンに関する情報は、[プロセスの編成をスケーリングする](scaling)を参照下さい。

Listing processes
プロセスのリスト化
-----------------

Get a list of processes on a given app:
アプリケーションにおけるプロセスのリストを取得して下さい。:

    :::term
    $ heroku ps
    === web: `bundle exec thin start -p $PORT -e production`
    web.1: up for 8h
    web.2: up for 3m

    === worker: `bundle exec stalk worker.rb`
    worker.1: up for 1m

The unix [watch utility](http://www.thegeekstuff.com/2010/05/watch-command-examples/) can be very handy in combination with the `ps` command.  Run `watch heroku ps` in one terminal while you add or remove dynos, deploy, or restart your app.

Unixの[watch utility](http://www.thegeekstuff.com/2010/05/watch-command-examples/)が、`ps`コマンドとの組み合わせで、とても使い勝手が良いでしょう。dynoを追加したり、リムーブしたり、アプリケーションをデプロイしたり、再起動させる場合に、1つのターミナル上で、`watch heroku ps`コマンドを実行して下さい。

Process restarts
プロセスの再起動
----------------

In normal operation, dynos never exit on their own; they are restarted when you deploy new code, change config vars, or run `heroku restart`.  The cases when the processes running in a dyno can exit are as follows:

通常のオペレーションでは、dynoはdyno自身では、終了することはあり得ません。新たなコードをデプロイしたり、変数設定を変更したり、`heroku restart`を実行した時に、dynoは、終了することとなります。dyno内で実行されているプロセスが終了するケースとして、下記のものがあります。:

* Defect in startup code - If your app is missing a critical dependency, or has any other problem during startup, it will exit immediately with a stack trace.

起動時のコードにおける欠陥 - もしアプリケーションが、クリティカルな依存性をミスしていたり、あるいは、起動時にその他の問題を抱えていた場合、スタックトレースを伴い、すぐに終了が実行されます。


* Transient error on a resource used during startup - If your app accesses a resource during startup, and that resource is offline, it may exit.  For example, if you're using Amazon RDS as your database and didn't create a security group ingress for your Heroku app, your app will generate an error or time out trying to boot.



* Segfault in a binary library - If your app uses a binary library (for example, an XML parser), and that library crashes, then it may take your entire application with it.  Exception handling can't trap it, so your process will die.

* バイナリのライブラリにおけるSegfault - アプリケーションがバイナリのライブラリを使用していて（例えば、XMLのパーサーのような）、そのライブラリがクラッシュした場合、


* Interpreter or compiler bug - The rare case of a bug in an interpreter (Ruby, Python) or in the results of compilation (Java, Scala) can take down your process.
* インタープリター、またはコンパイラーのバグ - レアケースではありますが、インタープリター（Ruby、 Python）のバグ、または、コンパイル（Java、 Scala）のバグは、プロセスを壊すこととなります。


As app developers, we tend to see the first two errors as "boot crashes" and the second two as "runtime crashes."  However, Heroku has [no way](http://en.wikipedia.org/wiki/Halting_problem) to distinguish these.  From the platform's perspective, all process crashes are alike.

アプリケーションの開発者として、2つのエラーを見る傾向があります。1つ目は、"boot crashes"で、2つ目は、"runtime crashes"です。しかしながら、Herokuでは、これらを区別する[方法](http://en.wikipedia.org/wiki/Halting_problem)がありません。プラットフォームの観点からは、プロセスがクラッシュすることは、全て同じようなもので区別がつかないのです。

Heroku's process restart policy is to try to restart crashed processes by spawning new dynos once every ten minutes.  This means that if you push bad code that prevents your app from booting, your app dynos will be started once, then restarted, then get a cool-off of ten minutes.  In the normal case of a long-running web or worker process getting an occasional crash, it will be restarted instantly without any intervention on your part.  If your process crashes twice in a row, it will stay down for ten minutes before the system retries.


Herokuにおけるプロセスの再起動ポリシーは、10分に1回新しいdynoを産み出すことで、クラッシュしたプロセスを再起動しようと試みます。このことは、もし起動を妨げるような悪いコードをプッシュした場合、アプリケーションのdynoは一度開始された後、再起動され、それから10分間の停止期間取ることとなります。時々クラッシュが発生するような長期間実行のwebやworkerのプロセスの一般的なケースとして、いかなる介入無しに、再起動が実施されることとなります。もし、プロセスが2回連続でクラッシュした場合、システムがリトライする前に、10分間のシステムダウンを取ることになります。


Graceful shutdown with SIGTERM
SIGTERMでのきれいなシャットダウン（Graceful shutdown）
------------------------------

The dyno manifold needs to stop or restart processes frequently - when you create a new [release](releases), when the dyno manifold needs to relocate your dyno, or when you request a manual restart with `heroku restart`.  In all cases, the dyno manifold will request that your processes shut down gracefully by sending them [`SIGTERM`](http://en.wikipedia.org/wiki/SIGTERM).

dyno manifoldは、しばしばプロセスを停止したり、再起動したりする必要あります。- 新たな[リリース](releases)を作成した場合や、dyno manifoldがdynoを再配置する必要が発生した場合、または、`heroku restart`コマンドで手動での再起動を要求した場合等です。全てのケースにおいて、dyno manifoldは、プロセスへ[`SIGTERM`](http://en.wikipedia.org/wiki/SIGTERM)を送信することで、プロセスをきれいにシャットダウンすることを要求します。

The application processes have ten seconds to shut down cleanly (ideally, they will do so more quickly than that).  During this time they should stop accepting new requests or jobs and attempt to finish their current requests, or put jobs back on the queue for other worker processes to handle.  If any processes remain after ten seconds, the dyno manifold will terminate them forcefully with `SIGKILL`.

アプリケーションのプロセスは、シャットダウンしきるのに、10秒を要します。（実際には、もう少し早くシャットダウンします。）この間、新たなリクエストやジョブを受け付けることはせず、現在のリクエストを全て終わらせようと試みるか、または他のworkerプロセスのキューへジョブを追加します。もし、10秒後に、何かしらのプロセスが残っていた場合、dyno manifoldは、`SIGKILL`を使い、それらの強制終了を行います。

We can see how this works in practice with a sample worker process.  We'll use Ruby here as an illustrative language - the mechanism is identical in other languages.  Imagine a process that does nothing but loop and print out a message periodically:

これらが実際にどのように動作するかを、サンプルのworkerプロセスで確認することが可能です。ここでは、説明としてRubyを使いますが、メカニズムはどの言語でも一緒です。ループとメッセージを継続的にプリントアウトすること以外は何もしない、プロセスをイメージして下さい。

    :::ruby
    STDOUT.sync = true
    puts "Starting up"

    trap('TERM') do
      puts "Graceful shutdown"
      exit
    end

    loop do
      puts "Pretending to do work"
      sleep 3
    end

If we deploy this (along with [the appropriate `Gemfile` and `Procfile`]
(https://github.com/adamwiggins/sigterm)) and `heroku ps:scale worker=1`, we'll see the process in its loop:

もし、これをデプロイしたとし（[適切な`Gemfile`と`Procfile`](https://github.com/adamwiggins/sigterm)で）、`heroku ps:scale worker=1`コマンドを実行すると、ループ内にプロセスを見れます。:

    :::term
    $ heroku logs
    2011-05-31T23:31:16+00:00 heroku[worker.1]: Starting process with command: `bundle exec ruby worker.rb`
    2011-05-31T23:31:17+00:00 heroku[worker.1]: State changed from starting to up
    2011-05-31T23:31:17+00:00 app[worker.1]: Starting up
    2011-05-31T23:31:17+00:00 app[worker.1]: Pretending to do work
    2011-05-31T23:31:20+00:00 app[worker.1]: Pretending to do work
    2011-05-31T23:31:23+00:00 app[worker.1]: Pretending to do work

Restart the dyno, which causes the dyno to receive `SIGTERM`:
dynoを再起動して下さい。dynoが`SIGTERM`を受信します。:

    :::term
    $ heroku restart worker.1
    Restarting worker.1 process... done

    $ heroku logs
    2011-05-31T23:31:26+00:00 app[worker.1]: Pretending to do work
    2011-05-31T23:31:28+00:00 heroku[worker.1]: State changed from up to starting
    2011-05-31T23:31:29+00:00 heroku[worker.1]: Stopping all processes with SIGTERM
    2011-05-31T23:31:29+00:00 app[worker.1]: Graceful shutdown
    2011-05-31T23:31:29+00:00 heroku[worker.1]: Process exited

Note that `app[worker.1]` logged "Graceful shutdown" (as we expect from our code); all the dyno manifold messages log as `heroku[worker.1]`.

`app[worker.1]`が"きれいなシャットダウン（Graceful shutdown）"とログ出力していることに注目して下さい。（記述したコードから期待される通り）dyno manifoldの全メッセージは、`heroku[worker.1]`としてログ出力されます。

If we modify `worker.rb` to ignore the `TERM` signal, like so:
`TERM`シグナルを無視するために`worker.rb`を修正するのであれば、以下のようになります。:

    :::ruby
    STDOUT.sync = true
    puts "Starting up"

    trap('TERM') do
      puts "Ignoring TERM signal - not a good idea"
    end

    loop do
      puts "Pretending to do work"
      sleep 3
    end

Now we see the behavior is changed:
挙動に変化があったことを見ることが出来ます。:

    :::term
    $ heroku restart worker.1
    Restarting worker.1 process... done

    $ heroku logs
    2011-05-31T23:40:57+00:00 heroku[worker.1]: Stopping all processes with SIGTERM
    2011-05-31T23:40:57+00:00 app[worker.1]: Ignoring TERM signal - not a good idea
    2011-05-31T23:40:58+00:00 app[worker.1]: Pretending to do work
    2011-05-31T23:41:01+00:00 app[worker.1]: Pretending to do work
    2011-05-31T23:41:04+00:00 app[worker.1]: Pretending to do work
    2011-05-31T23:41:07+00:00 heroku[worker.1]: Error R12 (Exit timeout) -> Process failed to exit within 10 seconds of SIGTERM
    2011-05-31T23:41:07+00:00 heroku[worker.1]: Stopping all processes with SIGKILL
    2011-05-31T23:41:08+00:00 heroku[worker.1]: Process exited

Our process ignores `SIGTERM` and blindly continues on processing.  After ten seconds, the dyno manifold gives up on waiting for the process to shut down gracefully, and kills it with `SIGKILL`.  It logs [Error R12](error-codes) to indicate that the process is not behaving correctly.
我々のプロセスは、`SIGTERM`を無視します。そして盲目的に処理を続けます。10秒後、dyno manifoldは、きれいにシャットダウンされるのを待つのを止めます。そして、`SIGKILL`でプロセスを強制終了します。プロセスが正常に動作していないことを伝える[Error R12](error-codes)のログが出力されます。

