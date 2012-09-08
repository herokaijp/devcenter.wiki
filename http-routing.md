The Heroku platform automatically load-balances and routes HTTP requests sent to your app's hostname(s) to your web dynos. The entry point for all applications on the [Cedar](cedar) stack is the `herokuapp.com` domain which offers a direct routing path to your web dynos.

## Routing mesh

Inbound requests are received by a load balancer that offers HTTP and SSL termination. From here they are passed directly to the routing mesh.

The routing mesh is responsible for determining the location of your application's web [dynos](dynos) within the [dyno manifold](dynos#the_dyno_manifold) and forwarding the HTTP request to one of these dynos. Dyno selection is performed using a random selection algorithm.

A request's unobfuscated path from the end-client through the Heroku infrastructure to your application allows for full support of HTTP 1.1 features such as chunked responses, long polling, and using an async webserver to handle multiple responses from a single web process.

## Timeouts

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