Herokuのプラットフォームは、自動的にロードバランスを実行し、アプリケーションのホスト名へ送信されるHTTPリクエストを
web dynoへルーティングします。[Cedar](cedar) stack上にある全てのアプリケーションのエントリポイントは、
`herokuapp.com`ドメインとなります。これがweb dynoへダイレクトなルーティングパスを提供してくれます。

## Routing mesh

インバウンドリクエストは、HTTPターミネーションとSSLターミネーションを提供するロードバランサにより受信されます。
インバウンドリクエストは、ここからrouting meshへとダイレクトに渡されます。

routing meshは、[dyno manifold](dynos#the_dyno_manifold)内でアプリケーションのweb [dynos](dynos)の
ロケーションを決定し、これらのdynoの1つへ、HTTPリクエストを転送する責任を負います。
dynoの選択は、ランダム選択のアルゴリズムを使い、動作します。

Herokuのインフラを経由する末端のクライアントからアプリケーションへの明瞭なパスのリクエストは、
HTTP 1.1の仕様をフルサポートしています。
chunkedレスポンスや、ロングポーリング、単一のwebプロセスから複数のレスポンスをハンドルするために
非同期webサーバの使用する、と言ったことをサポートしています。

## タイムアウト

`herokuapp.com`のHTTPスタックにおけるリクエストは、webプロセスがレスポンスデータ
（プロセスがアクティブであることを示す完了したレスポンス、もしくは若干のレスポンスデータ）
を返さなければならない初期値30秒の制限があります。
初期値30秒の制限内にレスポンスデータを返さないプロセスは、[H12](error-codes#h12__request_timeout)のエラーを
[logs](logging)に残すこととなります。

この初期レスポンスの後、今度は（クライアント、もしくはアプリのプロセスから）送信された各バイトへ、55秒の制限が設けられます。
もし、55秒の制限内でデータが何も送られなければ、コネクションは切られ、
[H15](error-codes#h15__idle_connection)のエラーがログとして残ります。


## 同時接続

`herokuapp.com`のルーティングスタックは、同時に1つ以上の接続をハンドルしたいと期待する
非同期、またはマルチスレッドのアプリに使用されます。

[Goliath](http://www.igvita.com/2011/03/08/goliath-non-blocking-ruby-19-web-server/)、
[Thin](http://macournoyer.com/blog/2009/06/04/pusher-and-async-with-thin/) （Async Sinatraのようなwebフレームワークに最適）のようなRubyのwebサーバ、または独自にカスタム可能な[EventMachine](http://rubyeventmachine.com/)のwebプロセスが例としてあげられます。

[Node.js](nodejs)のwebアプリ（[Express](http://expressjs.com/)で開発されるような）は、Python、Java、Scala、そしてClojureのアプリでも可能なように、ほぼ常にシングルプロセスにおいて複数のコネクションをハンドル可能です。

## Herokuのヘッダー

* `X-Request-Start`: リクエストがルーターによって受信された時のUnixタイムスタンプ（ミリ秒単位）
* `X-Heroku-Queue-Depth`: リクエストキューの深さ
* `X-Heroku-Queue-Wait-Time`: リクエストがルーター内で使用した時間（ミリ秒単位）

## キャッシュ

[Varnish](https://www.varnish-cache.org/)のようなリバースプロキシのキャッシュは、
上記したような高度なHTTPの仕様と互換性が無いので、機能として組み込まれておりません。

memcache系の[アドオン](https://addons.heroku.com/)の1つと適切なHTTPヘッダーを組み合わせることで、
Varnishに匹敵する仕様とパフォーマンスを提供し、さらに認証とページ有効期限を完全にコントロールすることが出来る恩恵を受けれます。

加えて、[S3](s3)上にアセットを保管すること、または[AWS CloudFront](http://aws.amazon.com/cloudfront/)のような
CDNを使うことは、より強固なキャッシュ性能を必要とするアプリケーションとっては、1つのオプションとなります。

## Websockets

WebSocketsは現在、未サポートです。

## gzipされたレスポンス

Cedar上のアプリへのリクエストは、アプリケーションサーバーへ直接生成されるので、
レスポンスの圧縮に関しては、ご自身のアプリケーション内にて行う必要があります。
-- nginxのようなHTTPサーバーを経由してプロキシされません --

