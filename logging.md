Herokuにおけるログとは、アプリケーションが実行中のプロセス、システムコンポーネント、後方で実行されるサービスの各アウトプットから収集された時系列イベントのストリームのことです。Herokuの[Logplex](http://www.heroku.com/how/observe)は、このような多種多様なソースからのログのストリームを単一のチャンネルへルーティングし、実に理解し易いログを収集するための基礎を提供します。

ログのタイプ
-------------

Herokuは、アプリケーションから3つのカテゴリのログを収集します。:

* App logs - アプリケーションからのアウトプットです。アプリケーション、アプリケーションサーバー、ライブラリ内から生成されるログを含むこととなります。（ログのフィルターが可能です: `--source app`）

* System logs - アプリケーションに代わって、Herokuのインフラが実行するアクションに関するメッセージ群です。以下のようなアクションがあります。: クラッシュしたプロセスの再起動、web dynoをアイドリングさせる、またはアイドリングから復帰させる、アプリケーションの問題によりエラーページを提供すると言ったアクションです。（ログのフィルターが可能です: `--source heroku`）

* API logs - あなたとその他開発者による管理者権限のアクションに関するメッセージ群です。以下のようなアクションがあります。: 新たなコードのディプロイ、プロセス形式のスケーリング、メンテナンスモードのOn・Offと言ったアクションです。（ログのフィルターが可能です: `--source heroku --ps api`）

ログへの書き込み
-------------------

Anything written to standard out (`stdout`) or standard error (`stderr`) is captured into your logs.  This means that you can log from anywhere in your application code with a simple output statement.  

標準出力（`stdout`）、または標準エラー出力（`stderr`）に書き込まれるものは全てログに保存されます。このことは、シンプルな出力文を追加すれば、アプリケーションコードのどこからでもログを取れることを意味します。

Rubyでは、このような感じです。:

    :::ruby
    puts "Hello, logs!"

Javaでは、このような感じです。:

    :::java
    System.err.println("Hello, logs!");
    System.out.println("Hello, logs!");

Cedarによりサポートされるその他言語も同じように可能です。

ログの検索
-------------

ログをフェッチするには:

    :::term
    $ heroku logs
    2010-09-16T15:13:46-07:00 app[web.1]: Processing PostController#list (for 208.39.138.12 at 2010-09-16 15:13:46) [GET]
    2010-09-16T15:13:46-07:00 app[web.1]: Rendering template within layouts/application
    2010-09-16T15:13:46-07:00 app[web.1]: Rendering post/list
    2010-09-16T15:13:46-07:00 app[web.1]: Rendered includes/_header (0.1ms)
    2010-09-16T15:13:46-07:00 app[web.1]: Completed in 74ms (View: 31, DB: 40) | 200 OK [http://myapp.heroku.com/]
    2010-09-16T15:13:46-07:00 heroku[router]: GET myapp.heroku.com/posts queue=0 wait=0ms service=1ms bytes=975
    2010-09-16T15:13:47-07:00 app[worker.1]: 2 jobs processed at 16.6761 j/s, 0 failed ...

この例では、アプリのweb dynoの1つからのログ、HerokuのHTTPルーターからのログ、アプリのワーカーの1つからのログを含んだ出力となっています。


logsコマンドは、デフォルトで100行のログを検索します。`--num`（または、`-n`オプション）を使うことで、1500行までのログをフェッチすることが可能です。:

    :::term
    $ heroku logs -n 200

ログのフォーマット
----------

ログの各行は、以下のような形式でフォーマットされています。:

    タイムスタンプ　ソース[プロセス]: メッセージ

* **タイムスタンプ** -　プロセス及びコンポーネントにより、ログが生成された日付と時間
* **ソース** - アプリケーションの全プロセス（webプロセス、バックグラウンドワーカー、cron）は、`app`と表示されます。Herokuの全システムコンポーネント（HTTPルーター、プロセスマネージャー）は、`heroku`と表示されます。
* **プロセス** - ログへ書き込みを行うプロセス、またはコンポーネントの名称のことです。例えば、worker #3は、`worker.3`と表示され、HerokuのHTTPルーターは、`router`と表示されます。
* **メッセージ** - ログの各行の中身のことです。

Realtime tail
-------------

Similar to `tail -f`, realtime tail displays recent logs and leaves the session open for realtime logs to stream in. By viewing a live stream of logs from your app, you can gain insight into the behavior of your live application and debug current problems. 

You may tail your logs using `--tail` (or `-t`).

    :::term
    $ heroku logs --tail

When you are done, press Ctrl-C to close the session.

フィルタリング
---------

特定のソース、特定のプロセス、またはその両方からログをフェッチしたい場合、`--source`（または、`-s`）と`--ps`（または、`-p`）のフィルタリング引数を使うことが可能です。:

    :::term
    $ heroku logs --ps router
	2012-02-07T09:43:06+00:00 heroku[router]: GET devcenter.heroku.com/stylesheets/dev-center/library.css dyno=web.5 queue=0 wait=0ms service=3ms status=200 bytes=1753
	2012-02-07T09:43:06+00:00 heroku[router]: GET devcenter.heroku.com/articles/bundler dyno=web.6 queue=0 wait=0ms service=61ms status=200 bytes=20375
	
	$ heroku logs --source app
	2012-02-07T09:45:47+00:00 app[web.1]: Rendered shared/_search.html.erb (1.0ms)
	2012-02-07T09:45:47+00:00 app[web.1]: Completed 200 OK in 83ms (Views: 48.7ms | ActiveRecord: 32.2ms)
	2012-02-07T09:45:47+00:00 app[worker.1]: [Worker(host:465cf64e-61c8-46d3-b480-362bfd4ecff9 pid:1)] 1 jobs processed at 23.0330 j/s, 0 failed ...
	2012-02-07T09:46:01+00:00 app[web.6]: Started GET "/articles/buildpacks" for 4.1.81.209 at 2012-02-07 09:46:01 +0000
	
	$ heroku logs --source app --ps worker
	2012-02-07T09:47:59+00:00 app[worker.1]: [Worker(host:260cf64e-61c8-46d3-b480-362bfd4ecff9 pid:1)] Article#record_view_without_delay completed after 0.0221
	2012-02-07T09:47:59+00:00 app[worker.1]: [Worker(host:260cf64e-61c8-46d3-b480-362bfd4ecff9 pid:1)] 5 jobs processed at 31.6842 j/s, 0 failed ...

プロセスによるフィルタリングの場合、基本名称の`--ps web`、完全一致名称の`--ps web.1`のどちらも使用可能です。

フィルターされたアウトプットのリアルタイムストリームを取得するために、`--tail`を使い、フィルタリングの切替を組み合わせることも可能です。

    :::term
    $ heroku logs --source app --tail

Syslog drains
-------------

Logplex drains allow you to forward your Heroku logs to an external syslog server for long-term archiving.  You must configure the service or your server to be able to receive syslog packets from Heroku, and then add its syslog URL (which contains the host and port) as a syslog drain.  Drain logs are delivered via the [syslog TCP protocol and the octet counting framing method](http://tools.ietf.org/html/draft-gerhards-syslog-plain-tcp-12#section-3.4.1).

Visit [Heroku Add-ons](http://addons.heroku.com/) to find log management services.

### Creating your own Syslog drain

You can run a standalone EC2 instance with Ubuntu and rsyslog.  To begin, boot an instance and allow Heroku's servers access to the syslog port:

    :::term
    $ ec2-run-instances -t t1.micro ami-6006f309
    $ ec2-authorize default -P tcp -p 514 -u 098166147350 -o logplex

After the instance has booted, ssh to it and edit `/etc/rsyslog.conf` to add the following lines:

    # provides TCP syslog reception
    $ModLoad imtcp
    $InputTCPServerRun 514

Restart rsyslog:

    :::term
    $ restart rsyslog

Now your instance is ready to receive syslog messages from Heroku.  Cut and paste your EC2 instance public IP or hostname into a drains add command:

    :::term
    $ heroku drains:add syslog://host1.example.com:514
    Drain syslog://host1.example.com:514 added to myapp

You can add multiple drains:

    :::term
    $ heroku drains:add syslog://host2.example.com:9999
    Drain syslog://host2.example.com:9999 added to myapp

And get a list of existing drains:

    :::term
    $ heroku drains
    syslog://host1.example.com:514
    syslog://host2.example.com:9999

To remove a drain:

    :::term
    $ heroku drains:remove syslog://two.example.org:584
    Removing syslog drain... done

### Security Access

When you use EC2 security groups, the hostname used when you add the drain must resolve to the [10/8 private IP address](http://en.wikipedia.org/wiki/CIDR_notation) of your instance (which must be in the us-east Amazon region). If you use the EC2 public IP address, or a name that resolves to the public IP address, then logplex will not be able to connect to your drain.