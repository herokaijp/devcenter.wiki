## Heroku ステータス

[Heroku ステータス](https://status.heroku.com/)ステータスはHerokuプラットフォームの現在のステータスとインシデントの履歴を提供します。Heroku ステータスは、Herokuプラットフォームのすべてのスタック(Aspen, Bamboo, Cedar)をカバーしています。また本番アプリケーションの円滑な運営のために必要な常用なアドオンのステータスもカバーしています。


## Heroku ステータスサイトへのアクセス

現在のステータスや問題の履歴は以下で確認出来ます。

[https://status.heroku.com](https://status.heroku.com)

Heroku クライアントからも現在のHerokuプラットフォームのステータスを確認出来ます。

    :::term
    $ heroku status
    === Heroku Status
    Development: No known issues at this time.
    Production:  No known issues at this time.

## ステータスの情報

[ステータスサイトでは](https://status.heroku.com)Herokuプラットフォームの現在のステータスは、ここ一ヶ月の稼働時間、最近のインシデント時間をProductionとDevelopmentに分けて表示しています。それらは自動アップデートされます。

**Production** には、少なくとも2つのweb dynosとProduction版データベース(もしくはまったくデータベースを利用していない)を利用した安定して稼働中のProductionアプリケーションに影響を与える問題が掲載されます。dynosやデータベース、キャッシュ機構(HTTPキャッシンクとmemcached)、また他のコンポーネント(DelayedJob workers, scheduler、など)やルーティングを含みます。

**Development** issues are those that affect the health of deployment workflow and tools. Includes deployment (git push, gem installation, slug compilation, etc.), general git activity, command line gem/API (scaling up/down, changing configuration, etc.), and related services (rake, console, db push/pull with TAPS, etc.). Development also includes issues specific to the operation of non-production applications such as unidling free 1-dyno apps and the operation of shared development databases.

**Development** には、

開発問題は、展開のワークフローとツールの健康に影響を与えるものである。展開が含まれています（gitのプッシュ、宝石のインストール、スラグのコンパイルなど）、一般的なgitの活動は、コマンドライン宝石/ API（/スケールアップダウン、構成変更など）、および関連サービス（熊手、コンソール、DBプッシュ/プルとTAPSなど）。開発はまた、無料の1ダイノアプリケーションと共有開発データベースの動作をunidlingなどの非本番アプリケーションの動作に固有の問題が含まれています。


Note that the uptime numbers are weighted averages based on the percentage of users affected and do not include third-party add-ons, even if they are reported as incidents on the status site.

## Getting notified when there is an incident

You can sign up for email or SMS alerts when there are issues affecting the platform. Go to the [status site](https://status.heroku.com) and click on [Subscribe to Notifications](https://status.heroku.com/#notifications). You can also follow the [twitter feed](https://twitter.com/herokustatus), [RSS feed](https://status.heroku.com/feed), or connect to the status site via its API.

## Actions to take when you suspect an outage

Check the status site if there is a current incident. If nothing is reported, or if you are experiencing something different than what is reported, [submit a support ticket](https://support.heroku.com/tickets/new).

## Heroku Status API v3

### Get current status

    :::term
    $ curl "https://status.heroku.com/api/v3/current-status"
    {"status":{"Production":"green","Development":"green"},"issues":[]}

### Get list of issues (optionally limited by date or count)

    :::term
    $ curl "https://status.heroku.com/api/v3/issues?since=2012-04-24&limit=1"
    [{"created_at":"2012-04-24T14:02:39Z","id":336,"resolved":true,"title":"Custom Domains: Errors Adding / Updating","updated_at":"2012-04-24T15:24:58Z","updates":[{"contents":"The fix has been applied, and custom domains are functioning as expected.\r\n\r\nFurther investigation shows that custom domains created or updated after 4/23/2012 19:50 UTC were affected.","created_at":"2012-04-24T15:24:58Z","id":980,"incident_id":336,"status_dev":"green","status_prod":"green","update_type":"resolved","updated_at":"2012-04-24T15:24:58Z"},{"contents":"All previously malfunctioning custom domains are now online.  Engineers are continuing to roll out the fix.","created_at":"2012-04-24T15:06:53Z","id":979,"incident_id":336,"status_dev":"green","status_prod":"green","update_type":"update","updated_at":"2012-04-24T15:06:53Z"},{"contents":"The issue has been identified and engineers are working to fix.","created_at":"2012-04-24T14:45:49Z","id":978,"incident_id":336,"status_dev":"green","status_prod":"green","update_type":"update","updated_at":"2012-04-24T14:45:49Z"},{"contents":"Engineers are still investigating the source of issues regarding custom domains. We have determined that only domains added or updated in the past 24 hours should be affected.\r\n\r\nWe'll continue to provide more information as it becomes available.","created_at":"2012-04-24T14:23:58Z","id":977,"incident_id":336,"status_dev":"green","status_prod":"green","update_type":"update","updated_at":"2012-04-24T15:08:53Z"},{"contents":"Engineers are investigating issues with custom domains around applications. We will provide more information as it becomes available.","created_at":"2012-04-24T14:02:39Z","id":976,"incident_id":336,"status_dev":"yellow","status_prod":"yellow","update_type":"issue","updated_at":"2012-04-24T14:02:50Z"}]}]

### Get a single issue by ID number

    :::term
    $ curl "https://status.heroku.com/api/v3/issues/336"
    {"created_at":"2012-04-24T14:02:39Z","id":336,"resolved":true,"title":"Custom Domains: Errors Adding / Updating","updated_at":"2012-04-24T15:24:58Z","updates":[{"contents":"The fix has been applied, and custom domains are functioning as expected.\r\n\r\nFurther investigation shows that custom domains created or updated after 4/23/2012 19:50 UTC were affected.","created_at":"2012-04-24T15:24:58Z","id":980,"incident_id":336,"status_dev":"green","status_prod":"green","update_type":"resolved","updated_at":"2012-04-24T15:24:58Z"},{"contents":"All previously malfunctioning custom domains are now online.  Engineers are continuing to roll out the fix.","created_at":"2012-04-24T15:06:53Z","id":979,"incident_id":336,"status_dev":"green","status_prod":"green","update_type":"update","updated_at":"2012-04-24T15:06:53Z"},{"contents":"The issue has been identified and engineers are working to fix.","created_at":"2012-04-24T14:45:49Z","id":978,"incident_id":336,"status_dev":"green","status_prod":"green","update_type":"update","updated_at":"2012-04-24T14:45:49Z"},{"contents":"Engineers are still investigating the source of issues regarding custom domains. We have determined that only domains added or updated in the past 24 hours should be affected.\r\n\r\nWe'll continue to provide more information as it becomes available.","created_at":"2012-04-24T14:23:58Z","id":977,"incident_id":336,"status_dev":"green","status_prod":"green","update_type":"update","updated_at":"2012-04-24T15:08:53Z"},{"contents":"Engineers are investigating issues with custom domains around applications. We will provide more information as it becomes available.","created_at":"2012-04-24T14:02:39Z","id":976,"incident_id":336,"status_dev":"yellow","status_prod":"yellow","update_type":"issue","updated_at":"2012-04-24T14:02:50Z"}]}