[Scheduler](http://addons.heroku.com/scheduler) is an [add-on](http://addons.heroku.com) for running jobs on your app at [scheduled time intervals](scheduled-jobs-custom-clock-processes), much like `cron` in a traditional server environment.

[Scheduler](http://addons.heroku.com/scheduler)は、アプリケーション上のジョブを[スケジュールされた時間帯](scheduled-jobs-custom-clock-processes)に実行する[アドオン](http://addons.heroku.com)です。トラディショナルなサーバー環境の`cron`に似ています。

<div class="warning" markdown="1">
Scheduler is a "best effort" service, meaning that execution is expected but not guaranteed. Scheduler is known to occasionally (but rarely) miss the execution of scheduled jobs. If scheduled jobs are a critical component of your application, **it is recommended to** [run a custom clock process](scheduled-jobs-custom-clock-processes) instead for more reliability, control, and visibility.

Schedulerはベストエフォート型のサービスです。ジョブが実行されることは予定となり、必ず保証されるものではありません。Schedulerは、時々（レアなケースですが）スケジュール化されたジョブの実行をし忘れることがあります。スケジュール化されたジョブの実行がアプリケーションのクリティカルなコンポーネントとなる場合、 [実行時間をカスタムしたプロセス](scheduled-jobs-custom-clock-processes)を走らせることを**推奨します。**　こちらの方が、信頼性があり、制御や視覚的な操作が可能となります。

</div>
<div class="warning" markdown="1">
Scheduler add-on runs [one-off dynos](one-off-dynos) that will count toward your [dyno-hours](usage-and-billing#one-off-dynos) that you will be charged for each month. 
Schedulerアドオンは、[one-off dynos](one-off-dynos)を実行します。[one-off dynos]は、毎月チャージされる[dynoの使用時間](usage-and-billing#one-off-dynos)に換算されます。

</div>

A dashboard allows you to configure jobs to run every 10 minutes, every hour, or every day, at a specified time.  When invoked, these jobs will run as [one-off dynos](one-off-dynos) and show up in your logs as a dyno named like `scheduler.X`.

ダッシュボードは、ジョブの実行をある特定の時間に、10分毎、1時間毎、1日毎に設定することが可能となります。ジョブの呼び出しが行われると[one-off dynos](one-off-dynos)として実行され、ログ上に`scheduler.X`のような形式で出力されます。

![Scheduler Dashboard](https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/37-original.jpg "Scheduler Dashboard")

## Installing the add-on
## アドオンのインストール

To use the Heroku Scheduler, install the add-on:
Schedulerを使用するには、アドオンのインストールが必要です。:

    :::term
    $ heroku addons:add scheduler:standard 


## Dyno-hour costs
## Dynoのコスト

Scheduler runs [one-off dynos](one-off-dynos) that will count towards your [dyno-hours](usage-and-billing#one-off-dynos) for the month. Dyno-hours from Scheduler tasks are counted just like those from `heroku run` or from scaled dynos. They will appear with a "scheduler" dyno type in your Heroku invoice.

Schedulerは、毎月の[dynoの使用時間](usage-and-billing#one-off-dynos)に換算される[one-off dynos](one-off-dynos)を実行します。Schedulerのタスクによるdynoの使用時間は、`heroku run`やdynoのスケールと同じ仕組みでカウントされます。Herokuからのインボイスには、"scheduler"タイプのdynoとして記載されます。

## Defining tasks
## タスクの定義

Tasks are any command that can be run in your application.
タスクは、アプリケーション上で実行可能なコマンドであれば、いかなる物も定義可能です。

For Rails, the convention is to set up `rake` tasks. To create your scheduled tasks in Rails, copy the code below into `lib/tasks/scheduler.rake` and customize it to fit your needs.

Railsでは、`rake`タスクをセットアップすることが規約です。Railsにスケジュールされたタスクをクリエイトするには、下記のコードを`lib/tasks/scheduler.rake`へコピーし、あなたのアプリケーション用にカスタマイズして下さい。

    :::ruby
    desc "This task is called by the Heroku scheduler add-on"
    task :update_feed => :environment do
      puts "Updating feed..."
      NewsFeed.update
      puts "done."
    end

    task :send_reminders => :environment do
      User.send_reminders
    end

For apps built on other frameworks or languages, another convention is to add a script to bin/ that will perform the task. An example `bin/clean-sessions` script:

その他のフレームワークや言語で作成されたアプリケーションでは、タスクとして動作するbin/配下へスクリプトを格納するのが規約となります。以下は、`bin/clean-sessions`スクリプトの例です。:

    :::ruby
    #!/usr/bin/env ruby
    require "sequel"
    DB = Sequel.connect ENV["DATABASE_URL"]
    puts "Cleaning old sessions..."
    DB["DELETE FROM sessions WHERE last_seen_at < ?", Time.now - 24*60*60]
    puts "done."

## Testing tasks
## タスクのテスト

Once you've written your task and see that is functioning locally, the next step is to deploy your application and test your task on Heroku. To do so, use `heroku run` to run your task on Heroku:
タスクを作成し、ローカルで機能していることを確認したら、次のステップは、Heroku上にアプリケーションをデプロイし、タスクのテストを行うことです。これを行うには、`heroku run`コマンドを使います。`heroku run`は、タスクをHeroku上で走らせるためのコマンドです。:

    :::term
    $ heroku run rake update_feed

The scheduler uses the same [one-off dynos](one-off-dynos) that `heroku run` uses to execute your jobs, so you can be assured that if it works with `heroku run`, it will work from the scheduler.
Schedulerは、`heroku run`コマンドがジョブを実行するのに使用する[one-off dynos](one-off-dynos)と同一のdynoを使用します。そのため、`heroku run`コマンドが正常に動作している場合、Schedulerでも同様に正常動作することとなります。

## Scheduling jobs
## ジョブのスケジュール

To schedule a frequency and time for a job, open the Scheduler dashboard by finding the app in [My Apps](https://api.heroku.com/myapps), clicking "General Info", then selecting "Scheduler" from the Add-ons drop down.  The dashboard can also be opened from the command:

ジョブを実行する頻度と時間をスケジュールするには、[My Apps](https://api.heroku.com/myapps)上で、対象のアプリを選択し、Schedulerのダッシュボードを開けて下さい。その後、"General Info"をクリックし、アドオンのドロップダウンから"Scheduler"を選択して下さい。ダッシュボードはコマンドからも起動させることが可能です。:

    :::term
    $ heroku addons:open scheduler

On the Scheduler Dashboard, click "Add Job...", enter a task, select a frequency, [dyno size](https://devcenter.heroku.com/articles/dyno-size) (1X or 2X), and next run time.

Schedulerのダッシュボード上で、"Add Job..."をクリックして下さい。タスクを入力し、頻度、[dynoサイズ](https://devcenter.heroku.com/articles/dyno-size) (1X か 2X)、次回の実行時間を選択します。


<div class="callout" markdown="1">
Note that the next run time for daily jobs is in UTC. If you want to schedule the job at a certain local time, add the proper UTC offset.

次回の実行時間は、UTCの時間帯で入力をお願いします。ジョブを特定のローカル時間でスケジュールしたい場合は、適切なUTCのオフセットを付加して下さい。
</div>

For example, add `rake update_feed`, select "Hourly" and ":30" to update feeds every hour on the half-hour. Then add `rake send_reminders`, select "Daily" and "00:00" to send reminders every day at midnight.

例えば、`rake update_feed`というジョブを追加するとした場合、ジョブの実行を毎時30分に実行するためには、"Hourly"と":30"を選択します。また、毎日夜中にリマインダーを送る`rake send_reminders`というジョブを追加するとした場合、"Daily"と"00:00"を選択して下さい。

Instead of specifying the command, you can specify a process type.  The command associated with the process type will then be executed, together with any parameters you supply.  See the syntax for [one-off dynos](one-off-dynos#one-off-dyno-execution-syntax) to learn more.

コマンドを明示する代わりにプロセスタイプを明示して下さい。コマンドはプロセスタイプと関連し、与えられたパラメータで実行されます。詳細は[one-off dynos](one-off-dynos#one-off-dyno-execution-syntax)のsyntaxの項を参照して下さい。

## Inspecting output
## アウトプットの検査

Logs for scheduled jobs go into your [logs](logging) as process `scheduler.X`:
スケジュール化されたジョブのログは、[logs](logging)に`scheduler.X`のプロセスとして登録されます。:

    :::term
    $ heroku logs --ps scheduler.1
    2011-02-04T14:10:16-08:00 heroku[scheduler.1]: State changed from created to starting
    2011-02-04T14:10:16-08:00 app[scheduler.1]: Starting process with command `bin/clean_sessions`
    2011-02-04T14:10:19-08:00 app[scheduler.1]: Deleting stale sessions...
    2011-02-04T14:10:27-08:00 app[scheduler.1]: done.
    2011-02-04T14:10:28-08:00 heroku[scheduler.1]: State changed from up to complete

The scheduled dyno is also visible with the `heroku ps` command:
スケジュール化されたdynoは、`heroku ps`コマンドで確認することが可能です。:

    :::term
    $ heroku ps
    === scheduler: `bin/clean_sessions`
    scheduler.1: complete for 5m

    === web: `bundle exec thin start -p $PORT -e production`
    web.1: idle for 3h

## Long-running jobs
## 長時間実行を要するジョブ

Scheduled jobs are meant to execute short running tasks or enqueue longer running tasks into a background [job queue](https://devcenter.heroku.com/articles/background-jobs-queueing). Anything that takes longer than a couple of minutes to complete should use a worker dyno to run.

スケジュール化されたジョブは、短時間で実行されるタスクを想定しています。時間を要するタスクは、バックグラウンドの[job queue](https://devcenter.heroku.com/articles/background-jobs-queueing)に入れられます。数分以上の時間を要するタスクは実行時、worker dynoを使用するべきです。

In order to prevent run-away jobs, jobs that run longer than their frequency will be terminated. For example, a job that runs every 10 minutes will be terminated after running for 10 minutes.

ジョブの暴走を防ぐために、ジョブが頻度以上に時間を要する場合、強制的に終了されます。例えば、10分毎に実行されるジョブは、実行後、10分が経過した時点で強制終了されます。

## Known issues and alternatives
## 既知の問題と代替

Scheduler is a best-effort service. There is no guarantee that jobs will execute at their scheduled time, or at all. Scheduler has a known issue whereby scheduled processes are occasionally skipped.

Schedulerは、ベストエフォートのサービスです。ジョブがスケジュールされた時間に実行される保証はありません。全く実行されない場合もあります。Schedulerは、スケジュールされたプロセスが時折スキップされる事象を既知の問題として認識しています。

An alternative to Heroku Scheduler is to run your own [custom clock process](scheduled-jobs-custom-clock-processes). This provides greater control and visibility into process schedule, and is **production deployments in which scheduled jobs are a critical component**. Please see [this article for more information](scheduled-jobs-custom-clock-processes). 

HerokuのSchedulerへの代替として、[custom clock process](scheduled-jobs-custom-clock-processes)を実行することが考えられます。この機能は、プロセスをスケジュールする作業に、より多くの制御とビジビリティを提供します。また、**スケジュール化されたジョブがクリティカルなコンポーネントである本番環境のデプロイ**に適しています。詳細な情報は[この記事](scheduled-jobs-custom-clock-processes)を参照して下さい。