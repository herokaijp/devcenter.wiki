`Procfile`は、Herokuのプラットフォーム上にあるアプリケーションのdynosにより実行されるコマンドが
何であるかを宣言するためのメカニズムです。それは、多種多様なHeroku dynoのラージスケールにおける
[process model](process-model)から生じています。
マルチタイプのワーカーや、[clock](scheduled-jobs-custom-clock-processes)のような単体プロセス、
TwitterのストリーミングAPIの使用者、と言ったいかなるプロセスタイプを宣言するために
`Procfile`を使うことが可能となります。

プロセスタイプのテンプレート
-----------------------

Procfileとは、アプリケーションにおけるプロセスタイプのリストのことです。
それぞれのプロセスタイプは、Procfileに記述されたプロセスが実行される時に実行されるコマンドの宣言となります。

[Cedar](cedar)スタック上では、全ての言語とフレームワークが、`web`プロセスタイプを宣言します。
このプロセスタイプは、アプリケーションサーバを起動させます。
[Rails 3](rails3)は、以下のプロセスタイプを管理しています。:

    web: bundle exec rails server -p $PORT

[Clojure](clojure)の`web`プロセスタイプは、このような感じとなります。:

    web: lein run -m demo.web $PORT

<div class="callout" markdown="1">
Herokuにより事前設定されているその他の環境変数は、コマンド内で参照することが出来ます。
最も有用なのは$PORT変数です。
</div>

Maven-generatedバッチファイルは、[Tomcat](create-a-java-web-application-using-embedded-tomcat)
Javaアプリケーションサーバーを実行します。:

    web: sh target/bin/webapp

多くのアプリが、これらのデフォルト値で事足りるでしょう。より洗練されたアプリ、アプリが必要とするランタイムプロセスを
より明確に宣言するのに推奨されるアプローチにこだわるのであれば、プロセスタイプを定義したいと思うかもしれません。
例えば、Railsアプリケーションは、このような追加のプロセスタイプで供給されます。

    worker:  bundle exec rake jobs:work

プロセスタイプの宣言
------------------------

プロセスタイプは、アプリのルートに置かれた`Procfile`というファイルを経由して宣言されます。
フォーマットは、１つのプロセスに対し１行となります。それぞれの行は、下記のようである必要があります。:

    <process type>: <command>

構文は次のように定義されます。:

* *&lt;process type&gt;* -- プロセス名として、英数値文字が使えます。　`web`, `worker`, `urgentworker`, `clock`等です。 
* *&lt;command&gt;* -- ２５５文字以下の文字列が使えます。プロセスを起動するためのコマンドラインです。`rake jobs:work`等です。

<p class="note" markdown="1">
`web`プロセスタイプは、HerokuのルーティングからHTTPトラフィックを受信する唯一のプロセスであるため、特別ですが、
その他のプロセスタイプは、任意で名称をつけることが可能です。
</p>

Foremanでのローカル開発
-------------------------------

ローカルの開発環境で開発やデバックを行う際、リモートの環境と同じ状態で実行することは重要です。
このことは、互換性が無いことや、発見が難しいバグを本番環境へディプイする前にキャッチすることを保証します。
また、個々のコマンドが独立して機能する一連の流れに代わり、１つの集合体としてアプリケーションを扱います。

[Foreman](http://blog.daviddollar.org/2011/05/06/introducing-foreman.html)は、`Procfile`の後方で動作する
アプリを動かすためのコマンドラインツールです。Heroku Toolbeltにより自動的にインストールされ、
Ruby Gemとしても利用可能です。

Procfileに`web`と`worker`の両方を管理している場合、Foremanは、ターミナル上に割り込む形で、
そのプロセスの内１つを開始させます。

Foremanでアプリを動かしてみて下さい。:

    :::term
    $ foreman start
    18:06:23 web.1     | started with pid 47219
    18:06:23 worker.1  | started with pid 47220
    18:06:25 worker.1  | (in /Users/adam/myapp)
    18:06:27 web.1     | => Awesome web application server output

<div class="callout" markdown="1">
webプロセスは、5000番のポート上にロードします。なぜなら、Foremanが`$PORT`環境変数のデフォルト値として、この値を提供するからです。
この値は、ディプロイ時にHerokuのプラットフォームで使われるため、webプロセスが、このポート番号を受け入れることは重要なことです。
</div>

アプリをローカルでテストすることが出来ました。終了させるには、Ctrl-Cを押して下さい。

ローカル環境変数のセッティング
-----------------------------

プロジェクトディレクトリの`.env`ファイル内に保存される変数は、Foremanにより実行時、環境へ追加されます。
例えば、開発環境へ`RACK_ENV`をセットすることが出来ます。

    :::term
    $ echo "RACK_ENV=development" >>.env
    $ foreman run irb
    > puts ENV["RACK_ENV"]
    > development


`.env`ファイルは、ソースコントロールへコミットしないで下さい。`.env`ファイルは、ローカル設定にのみ使われるべきです。

Herokuへのディプロイ
-------------------

Herokuによりサポートされているほとんどの言語で書かれたアプリをディプロイするのに、`Procfile`は必要はありません。
プラットフォームが使われている言語を自動的に検知し、アプリケーションサーバーを起動するために、デフォルトの`web`プロセスタイプを
クリエートしてくれます。

明確に`Procfile`をクリエートすることは、アプリケーションにおける、より上位のコントロールと柔軟性を保つために推奨されます。

Herokuが、Procfileを使えるようするために、`Procfile`をアプリケーションのルートへ追加し、Herokuへプッシュして下さい。:

    :::term
    $ git add .
    $ git commit -m "Procfile"
    $ git push heroku
    ...
    -----> Procfile declares process types: web, worker
           Compiled slug size is 10.4MB
    -----> Launching... done
           http://strong-stone-297.herokuapp.com deployed to Heroku

    To git@heroku.com:strong-stone-297.git
     * [new branch]      master -> master

実行するプロセスの数を決定するために、`heroku ps`を使用して下さい。表示されるリストは、左側のカラムが
プロセスタイプを指し、右側のカラムがプロセスタイプに対応するコマンドを指しています。:

    :::term
    $ heroku ps
    === web: `bundle exec rails server -p $PORT`
    web.1: up for 2m

全てのプロセスタイプから収集されたログメッセージのリストを参照するために、`heroku logs`を使用して下さい。

    :::term
    $ heroku logs
    2011-04-26T01:24:20-07:00 heroku[slugc]: Slug compilation finished
    2011-04-26T01:24:22+00:00 heroku[web.1]: Running process with command: `bundle exec rails server mongrel -p 46999`
    2011-04-25T18:24:22-07:00 heroku[web.1]: State changed from created to starting
    2011-04-25T18:24:29-07:00 heroku[web.1]: State changed from starting to up
    2011-04-26T01:24:29+00:00 app[web.1]: => Booting Mongrel
    2011-04-26T01:24:29+00:00 app[web.1]: => Rails 3.0.5 application starting in production on http://0.0.0.0:46999
    2011-04-26T01:24:29+00:00 app[web.1]: => Call with -d to detach
    2011-04-26T01:24:29+00:00 app[web.1]: => Ctrl-C to shutdown server

プロセスタイプのスケーリング
----------------------

Herokuは、１つの`web`プロセスを自動的に走らせますが、他のプロセスタイプはデフォルトでは開始されません。
workerを起動させるために、１dynoだけスケールする必要があります。:

    :::term
    $ heroku ps:scale worker=1
    Scaling worker processes... done, now running 1

新たなプロセスタイプが走っていることを見るために、`ps`をチェックして下さい。例えば、以下のようになります。:

    :::term
    $ heroku ps
    === web: `bundle exec rails server -p $PORT`
    web.1: up for 2m

    === worker: `env QUEUE=* bundle exec rake resque:work`
    worker.1: up for 5s

workerプロセスタイプからのメッセージを参照するために、`heroku logs -ps worker`を使用して下さい。:

    :::term
    $ heroku logs -ps worker
    2011-04-25T18:33:25-07:00 heroku[worker.1]: State changed from created to starting
    2011-04-26T01:33:26+00:00 heroku[worker.1]: Running process with command: `env QUEUE=* bundle exec rake resque:work`
    2011-04-25T18:33:29-07:00 heroku[worker.1]: State changed from starting to up
    2011-04-26T01:33:29+00:00 app[worker.1]: (in /app)

The output we see here matches our local output from Foreman, interleaved with system messages from the Heroku process manager about the state of the process.
ここで参照するアウトプットは、Foremanからのアウトプットをローカルで参照するのと同じような結果となります。
Herokuのプロセスマネージャーからプロセスの状態に関するシステムメッセージが割り込まれ

You can scale up higher with the same command.  For example, two web processes and four worker processes:

    :::term
    $ heroku ps:scale web=2 worker=4
    Scaling web processes... done, now running 2
    Scaling worker processes... done, now running 4

    $ heroku ps
    === web: `bundle exec rails server -p $PORT`
    web.1: up for 7m
    web.2: up for 2s

    === worker: `env QUEUE=* bundle exec rake resque:work`
    worker.1: up for 7m
    worker.2: up for 3s
    worker.3: up for 2s
    worker.4: up for 3s

[Read more about scaling.](scaling)

More Process Type Examples
--------------------------

The `Procfile` model of running processes is extremely flexible.  You can run any number of processes with whatever arbitrary commands you want, and scale each independently.

For example, using Ruby you could run two types of queue workers, each consuming different queues:

    worker:        env QUEUE=* bundle exec rake resque:work
    urgentworker:  env QUEUE=urgent bundle exec rake resque:work

These can then be scaled independently.

    :::term
    $ heroku ps:scale worker=1 urgentworker=5

Further Reading
---------------

* [Applying the Unix Process Model to Web Apps](http://adam.heroku.com/past/2011/5/9/applying_the_unix_process_model_to_web_apps/)
* [Introducing Foreman](http://blog.daviddollar.org/2011/05/06/introducing-foreman.html)
* [Foreman man page](http://ddollar.github.com/foreman/)