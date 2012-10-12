Herokuのプラットフォームは、自動的にロードバランスを実行し、アプリのホスト名へ送信されるHTTPリクエストを
web dynoへルートします。[Cedar](cedar) stack上にある全てのアプリケーションのエントリポイントは、
`herokuapp.com`ドメインとなります。これがweb dynoへダイレクトルーティングパスを提供してくれます。

## Routing mesh

インバウンドリクエストは、HTTPターミネーションとSSLターミネーションを提供するロードバランサにより受信されます。
ここからインバウンドリクエストがrouting meshへとダイレクトに渡されます。

routing meshは、[dyno manifold](dynos#the_dyno_manifold)内で、アプリケーションのweb [dynos](dynos)の
ロケーションを決定し、これらのdynoの1つへ、HTTPリクエストを転送する責任を負います。
dynoの選択は、ランダム選択のアルゴリズムを使い、動作します。

Herokuのインフラを経由する末端のクライアントからアプリケーションへの明瞭なパスのリクエストは、
HTTP 1.1の仕様をフルサポートしています。
chunkedレスポンスや、ロングポーリング、単一のwebプロセスから複数のレスポンスをハンドルするために
非同期webサーバの使用と言ったものをサポートしています。

## タイムアウト

Requests on the `herokuapp.com` HTTP stack have an initial 30 second window in which the web process must return response data (either the completed response or some amount of response data to indicate that the process is active). Processes that do not send response data within the initial 30-second window will see an [H12](error-codes#h12__request_timeout) error in their [logs](logging).

After the initial response, each byte sent (either from the client or from your app process) resets a rolling 55 second window. If no data is sent during this 55 second window then the connection is terminated and a [H15](error-codes#h15__idle_connection) error is logged.

## Simultaneous connections

The `herokuapp.com` routing stack can be used for async or multi-threaded apps that wish to handle more than one connection simultaneously.

Ruby webservers such as [Goliath](http://www.igvita.com/2011/03/08/goliath-non-blocking-ruby-19-web-server/), [Thin (with a suitable web framework such as Async Sinatra)](http://macournoyer.com/blog/2009/06/04/pusher-and-async-with-thin/), or your own custom [EventMachine](http://rubyeventmachine.com/) web process are some examples.

[Node.js](nodejs) web apps (such as those built with [Express](http://expressjs.com/)) can almost always handle multiple connections in a single process, as can most Python, Java, Scala, and Clojure apps.

## Heroku headers

* `X-Request-Start`: unix timestamp (milliseconds) when the request was received by the router
* `X-Heroku-Queue-Depth`: depth of request queue
* `X-Heroku-Queue-Wait-Time`: time (milliseconds) the request spent in the router

## Caching

A reverse proxy cache, such as [Varnish](https://www.varnish-cache.org/), is not included as it is not compatible with the advanced HTTP features described above.

Pairing one of the memcache [add-ons](https://addons.heroku.com/) with proper HTTP headers offer features and performance comparable to Varnish but with the additional benefit of giving you complete control over authentication and page expiration.

Additionally, [storing assets on S3](s3) or using a CDN like [AWS CloudFront](http://aws.amazon.com/cloudfront/) is an option for those applications requiring more robust cache capabilities.

## Websockets

WebSockets are not yet supported.

## Gzipped responses

Since requests to Cedar apps are made directly to the application server -- not proxied through an HTTP server like nginx -- any compression of responses must be done within your application.