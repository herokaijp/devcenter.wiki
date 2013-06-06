Herokuのプラットフォームの様々なコンポーネントに課される制限についての記事です。この記事では、コネクション数など、制限についてのみ記載しています。データベースが持つ能力など機能の話には言及しません。

制限を設けるのには様々な理由があります。時に制限は、基盤となるプラットフォームが構築されている方法を理由として存在しています。例えば、Herokuは1500行以上のログの履歴を保持しません。(ロギング用のアドオンを介して、残りのログを利用することは可能です)。また時に制限、良いユーザーとしての振る舞いを強制します。APIのリクエストは1時間に1500回以内と決められています。

各制限事項は、別のドキュメントの制限に関するドキュメントをリンクしてあります。リンク先の記事でより多くの情報が得られるでしょう。

## Logplex

### ログの履歴制限

Herokuは最新の1500行のログしか保持しません。もしそれ以上を保持したい場合はherokuのsyslog drain機能を用いて自身でログを管理して下さい。

[参照記事](wiki/logging#log-history-limits)

## ルーター

### HTTPタイムアウト

HTTP requests have an initial 30 second window in which the web process must return response data (either the completed response or some amount of response data to indicate that the process is active). Processes that do not send response data within the initial 30-second window will see an H12 error in their logs.

After the initial response, each byte sent (either from the client or from your app process) resets a rolling 55 second window. If no data is sent during this 55 second window then the connection is terminated and a H15 error is logged.

[Source](http-routing#timeouts)

### HTTP response buffering

The router maintains a 1MB buffer for responses from the dyno per connection.

[Source](http-routing#response-buffering)

### HTTP request buffering

When processing an incoming request, a router sets up an 8KB receive buffer and begins reading the HTTP request line and request headers. Each of these can be at most 8KB in length, but together can be more than 8KB in total. Requests containing a request line or header line longer than 8KB will be dropped by the router without being dispatched.

[Source](http-routing#request-buffering)

## Dynos

### Dyno memory

Each dyno is allocated 512MB of memory.

[Source](dynos#memory-behavior)

### Attached one-off dyno timeout

Connections to one-off dynos will be closed after one hour of inactivity (in both input and output). When the connection is closed, the dyno will be sent SIGHUP. This idle timeout helps prevent unintended charges from leaving interactive console sessions open and unused.

[Source](one-off-dynos#one-off-dyno-timeout)

### Config vars

Config var data (the collection of all keys and values) is limited to 16kb for each app.

[Source](config-vars#limits)

### Boot timeout

The web process in a dyno may not take more than 60 seconds to bind to its assigned $PORT. 

[Source](error-codes#r10-boot-timeout)

### Exit timeout

When a dyno is killed or restarted, the processes within the dyno have 10 seconds in which to exit on receiving a SIGTERM. The process is sent SIGKILL to force an exit after this 10 seconds.

[Source](error-codes#r12-exit-timeout)

### Dyno memory restarts

If the memory size of your dyno keeps growing until it reaches three times (512MB x 3 = 1.5GB) its quota, the dyno manifold will restart your dyno with an R15 error.

[Source](dynos#memory-behavior)

### Dyno restart limits

Heroku’s dyno restart policy is to try to restart crashed dynos by spawning new dynos once every ten minutes. This means that if you push bad code that prevents your app from booting, your app dynos will be started once, then restarted, then get a cool-off of ten minutes. In the normal case of a long-running web or worker process getting an occasional crash, the dyno will be restarted instantly without any intervention on your part. If your dyno crashes twice in a row, it will stay down for ten minutes before the system retries.

[Source](dynos#automatic-dyno-restarts)

### Dyno scale

By default, a process type can't be scaled to more than 100 dynos.  Contact support to raise this limit for your application.

[Source](scaling#limits)

### Processes / threads

No more than 256 created processes/threads can exist at any one time in a dyno - whether they're executing, sleeping or in any other state.  Note that the dyno counts threads and processes towards this limit.  For example, a dyno with 255 threads and one process is at the limit, as is a dyno with 256 processes.

[Source](dynos)

## Build

### Slug size

Your slug size is displayed at the end of a successful compile. The maximum slug size is 200MB; most apps should be far below this limit.

[Source](slug-compiler#slug-size)

### Slug compilation

Slug compilation is limited to 15 minutes.

[Source](/articles/slug-compiler#time-limit)

## Heroku Postgres

### Dataclips row limits

Dataclips may return up to 29,999 rows.

[Source](dataclips#limits)

### Dataclips query limit timeout

Dataclips will cancel queries after 10 minutes, by default.  This is configurable.

[Source](dataclips#limits)

### Production tier

* Maximum of 500 connections
* 1 TB of storage
* In-memory cache ([size dependent on plan](https://postgres.heroku.com/pricing))

[Source](heroku-postgres-plans#production-tier)

### Starter tier

* Enforced row limits of 10,000 rows for `dev` and 10,000,000 for `basic` plans
* Maximum of 20 connections
* No in-memory cache

[Source](heroku-postgres-plans#starter-tier)

## API

### Heroku API limits

The rate limit on calls to the Heroku API is 1200 calls per hour.

[Source](https://devcenter.heroku.com/articles/platform-api-reference#overview)