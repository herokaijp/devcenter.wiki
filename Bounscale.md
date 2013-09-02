BounscaleはRailsアプリケーションを自動的にスケールしてくれるアプリケーションです。自動的なスケーリングは、アプリケーションのレスポンスタイムの一貫性の維持や、Dynoのコストの削減などを含んだ様々な利益をもたらします。
<!-- Bounscale is an add-on that auto-scales Rails applications. Auto-scaling has several benefits including maintaing consistent app response times and reducing dyno costs. -->

Bounscale は`bounscale`というRackのミドルウェア(Gemとしてパックされています)を使って自動的なスケーリングを実装し、Rails 2.3, 3.0, 3.2 と Ruby 1.9.2, 1.9.3 のCedarスタックをサポートしています。
<!-- Bounscale implements auto-scaling with the use of the `bounscale` RackMiddleware (packaged as a gem) and is supported on Rails 2.3, 3.0 or 3.2 and on the Cedar stack with Ruby 1.9.2 or 1.9.3. -->

[実験的サポート] node.js v0.10.15 / Express 3.3.5, Play Framework 2.1.3 / Scala 2.10
<!-- [EXPERIMENTAL SUPPORT] node.js v0.10.15 / Express 3.3.5, Play Framework 2.1.3 / Scala 2.10 -->

## 始めましょう
### Ruby/Rails

以下を、あなたのプロジェクトのGemfileに追加してください : 
<!-- Add the following to your project’s Gemfile: -->

```ruby
gem 'bounscale'
```

(Rails3ではなく) Rails2では、以下を`config/environment.rb`に追加してください : 
<!--  On Rails2 (not Rails3), add the following to your `config/environment.rb`: -->

```ruby
config.after_initialize do
  require 'bounscale'
end
```

### [実験段階] node.js / Express
以下をプロジェクトのpackage.jsonに追加してください。
<!-- Add the following to your project's package.json -->
 
```javascript:package.json
{
...
  "dependencies": {
...
    "bounscale": "*"
  },
...
}
```

そして、以下をapp.jsに追加してください。
"app.use"という段落の一番上に行を挿入する必要があります。
<!-- And add the following to your project's app.js.
 You have to insert a line on the top of "app.use" paragraph. -->
 
```javascript:app.js
...
app.set(.....);
app.set(.....);
app.use(require('bounscale')); // <-- insert here
app.use(.....);
app.use(.....);
...
```

### [実験段階] Play Framework2 / Scala

以下をあなたのプロジェクトのproject/Build.scalaに追加してください。
<!-- Add the following to you project's project/Build.scala -->
 
```project/Build.scala
...
object ApplicationBuild extends Build {
...
  val appDependencies = Seq(
    "bounscale" % "bounscale_2.10" % "0.0.1" // <--here
  )

  val main = play.Project(appName, appVersion, appDependencies).settings(
    resolvers += "Bounscale Maven Repository on Github" at "http://bounscale.github.io/maven/" // <--here
  )
}
```

そして以下のように、あなたのアプリケーションディレクトリの中に、"Global.scala"というファイルを作成してください。
<!--  And create a file named "Global.scala" in your app dir like following. -->

```Global.scala
import play.api.GlobalSettings
import play.api.mvc.WithFilters
import com.bounscale.BounscaleFilter

object Global extends WithFilters(
    new BounscaleFilter) with GlobalSettings
```

## アドオンのインストール

アドオンを追加するために、以下のコマンドを入力してください : 
<!-- Type the following command to add the add-on: -->

```term
 $ heroku addons:add bounscale
```

## Bounscale のデフォルトの設定

Herokuのアプリケーションの画面へ移動し、BounscaleがAddonsに追加されているかを確認してください。
<!-- Go to Heroku’s Application screen and check that Bounscale has been added to Addons. -->

AddonsにBounscaleが追加されているのを確認した後に、Bounscaleアドオンをクリックしてください。
<!-- Click the Bounscale add-on after confirming that Bounscale is added to Addons. -->

 ![sample01](https://s3.amazonaws.com/bounscale/sample01.png)

Bounscaleボタンをクリックしたあとに、以下の画面が現れます。そうしたら、以下の３項目を入力してください : 
<!-- The following screen will appear after you click the Bounscale button. Then, enter the following three: --> 

 1. APIキー

 HerokuアカウントのAPIキーを入力してください。
 <!-- Enter your Heroku account’s API key. -->

 `Heroku’s Dashboard > Account > API Key`と下り、
 "Show API Key" ボタンをクリックすることで、
 APIキーを手に入れる事が出来ます。
 <!-- You can obtain an API key by going to
 `Heroku’s Dashboard > Account > API Key`
 and clicking the Show API Key button. -->

 2. Web URL
 
 モニタリングしたいWebアプリケーションのURLを入力してください。
 <!-- Enter a URL you wish the application to monitor. -->

 3. タイムゾーン
 
 あなたがいる場所のタイムゾーンを選択してください。
 <!-- Select the time zone of your location. -->

 タイムゾーンを選択したら、Saveボタンをクリックしてください。
 <!-- Click the Save button after selecting the time zone. --> 

 ![sample02](https://s3.amazonaws.com/bounscale/sample02.png)

もしBounscaleのホームページが表示されたら、設定は完了です。
<!-- If Bounscale’s homepage is displayed, the setting is complete. -->

デフォルトではデータが存在しないため、設定が完了した後、すぐには図は表示されません。Bounscaleは約５分から１０分でアプリケーションのデータを手に入れ、図の表示を始めます。
<!-- No charts are displayed immediately after the setting is complete as there is no data by default. Bounscale will obtain application data and start displaying charts after around 5-10 minutes. -->

 ![sample03](https://s3.amazonaws.com/bounscale/sample03.png)

## 自動スケーリングの設定

 Auto Scale Setting 画面は、自動スケーリングがあなたが設定したスケーリングに関する項目にそって適切に動くように、操作する画面です。
 <!-- The Auto Scale Settings screen is a screen that controls so that auto-scaling is performed appropriately according to the auto scaling-related settings you made. -->

 ![sample04](https://s3.amazonaws.com/bounscale/sample04.png)

### (a) Auto Scale

  Auto Scaleで自動スケーリングのON/OFFを切り替えることができます。 有効になっている時は、図のデータを取得し、ロードが重い状況になったら自動スケーリングを行います。無効になっているときは、図のデータを取得しますが、自動スケーリングは一切行いません。
  <!-- You can turn on/off auto-scaling at Auto Scale. When enabled, Auto Scale obtains chart data and performs auto-scaling when the heavy load conditions are met. When disabled, Auto Scale obtains chart data but does not perform auto-scaling at all. -->

  始めに使い始める時は、Auto Scaleを一度無効に設定し、集まった図のデータを元にした適切な閾値を設定した後に有効化する事をオススメします。
  <!-- It is recommended to set Auto Scale to “Disabled” once when you first use it, and set it to “Enabled” after setting the appropriate threshold based on the chart data gathered. -->

### (b) Dyno Limit
  
  Dyno Limitでは、自動スケーリングによって変更されるDynoの数の幅を設定することができます。どんなにロードが小さくでも、Dynoの最小の数は、指定された値を下回ることはありません。どんなにロードが小さくでも、Dynoの最大の数は、指定された値を上回ることはありません。
  <!-- You can set the range of the number of Dynos that is modified by auto-scaling at Dyno Limit. The minimum number of Dynos cannot be less than the designated value, however little the load is. The maximum number of Dynos cannot be more than the designated value, however little the load is. -->

  Dynoの最小値は最低限のパフォーマンスを保証する数字に設定してください。また、Dynoの最大数はコストに見合うような値に設定しましょう。「Current Dyno :」は現在のDynoの数を表示します。
  <!-- Set the minimum number of Dynos to a numeric value that secures the minimum performance. Also, set the maximum number of Dynos to a numeric value according to costs. In addition, “Current Dyno” shows the current number of Dynos. -->

### (c) Response Time
  
  Bounscaleは、２つの指標が両方とも "high load" となった時にスケールアウトを実行します。
  <!-- Bounscale’s scale-out is performed when the status of both of the two indicators has become “high load”. -->

  "Response Time" という指標は、BounscaleからアプリケーションURLへ実際に発行されたHTTPリクエストのレスポンスタイムになります。
  <!-- The indicator “ResponseTime” is a response time in which an HTTP request was actually issued from Bounscale to the applicable URL. -->

  この指標は、アプリケーション上の負荷を測る一番重要な項目であり、いつも使う物になるでしょう。"Response Time"をクリックすることで、レスポンスタイムを確認するURLを設定することができます。
  <!-- This indicator is the most important item to measure the load on the application and you will always use it. You can set the URL monitoring the response time by clicking “Response Time”. --> 

  平均的なアプリケーションのレスポンスタイムを返すURLを設定する事をオススメします。
  <!-- It is recommended to set a URL that returns the average application response time. -->

### (d) Optional indicators

 二つ目のオプションの指標を、ドロップダウンボックスから選択してください。オプションの指標は以下のようなものがあります : 
 <!-- Select the second optional indicator from the drop-down box. Optional indicators are as follows: -->

 * Busyness [%]

  Busyness [%] はDynoが、ある量の時間やウェイトタイムの中で、リクエストを処理している間の持続時間を計測し、その割合を0%から100%の中で表示します。
  <!-- Busyness [%] is an indicator that measures the duration during which Dynos are processing requests in a certain amount of time and the wait time and shows its ratio between 0% and 100%. -->

  例えば、１０秒間の間でリクエストが処理されるのに６秒かかり、リクエストのためにDynoが４秒待っていたとするならば、結果は60%になります。
  <!-- For instance, the output is 60[%] if a request is processed for 6 seconds and Dyno waits 4 seconds for a request in a period of 10 seconds. -->

 * CPU[ms]
  
  CPU [ms] は CPUの使用時間を示す指標です。
  <!-- CPU [ms] is an indicator that shows the duration of the use of the CPU. -->

 * Memory [MB]

  Memory [MB] はメモリの使用量を示す指標です。
  <!-- Memory [MB] is an indicator that shows the amount of memory in use. -->

 * Throughput [response/min]

  Throughput [response/min] は１分間あたりで返されるレスポンスの数を示す指標です。
  <!-- Throughput [response/min] is an indicator that shows the number of responses returned per minute.  -->

### (e)(f) Charts

  Chartsでは、スケールアウトする閾値を選ぶ事が出来ます。左側のノブで、固定の指標であるレスポンスタイムの閾値を設定できます。また、オプションの指標であるCPUの閾値を右側のノブで設定することができます。もし、２つの指標の両方の閾値が超えた場合、アプリケーションの負荷を減らすためにBounscaleはスケールアウトを行います。
  <!-- You can select thresholds to scale out at Charts. You can set the ResponseTime threshold, which is a fixed indicator, with the knob on the left. Also, you can set the CPU threshold, which is an optional indicator, with the knob on the right. If both of the thresholds set for the two indicators are exceeded, Bounscale will scale out to reduce the load on the application. -->

### (g) Interval
  
  Intervalで、データを集めるインターバルを設定する事が出来ます。インターバルが少なくなればなるほど、Dynoの数が急に増えたり減ったりします。
  <!-- You can set the interval at which data is obtained at Interval. The shorter the interval, the more suddenly the number of Dynos increases/decreases. -->

### (h) ScaleIn

  Bounscaleのスケールインは、レスポンスタイムだけがある基準値を下回った時に起こります。_ScaleIn_を使ってスケールインするレスポンスタイムを設定する事が出来ます。可能な限り低い値が設定される事が推奨されます。これは、Bounscaleが、アプリケーションの負荷が完全に落ち着いていないときにスケールインすることを防ぐ意味があります。
  <!-- Bounscale’s scale-in is performed when the response time alone becomes lower than a certain threshold. You can set the response time to scale in with _ScaleIn_. It is recommended to set this value as low as possible. This is to prevent Bounscale from scaling in when the load on the application is not fully settled.  -->

### (i) Save Button
 
 設定が完了したら、Save ボタンをクリックしてください。
 <!-- Click the Save button after the setting is complete. -->

## 一度 Bounscale が運用に入ったら

一度Bounscaleが実際の運用に入ったら、以下のガイドラインを参考に日頃から自動スケーリングの設定を最大限活用できるよう、Dyno History画面を確認してください。
<!-- Once Bounscale is in actual operation, refer to the Dyno History screen to optimize the auto-scale settings on a regular basis with reference to the following guidelines: -->

 ![sample04](https://s3.amazonaws.com/bounscale/sample07.png)

* 十分なレスポンスタイムが維持できているかどうか
* もしレスポンスタイムが十分でなければ、不十分なレスポンスによる混雑によってDynoの数が増えているかどうかを確認してください。
  * もしDynoの数が増えていなければ、閾値やオプションの指標を適切に調整してください。
* もしレスポンスタイムがDynoの数を増やしても改善しない場合、Bounscaleで取り扱う事はできません。
  * ボトルネックになるような、DBサーバなどのアプリケーション以外の何かの可能性を調査してください。
* もし自動スケーリングが負荷がそんなに高くない場所で行われた場合、同様に閾値やオプションの指標を適切に調整してください。

<!--
* Check if enough response time is maintained.
* If the response time is not enough, check if the number of Dynos has increased in conjunction with the insufficient response time.
  * If the number of Dynos has not increased, adjust the thresholds and optional indicators appropriately.
*  If the response time does not improve despite an increase in the number of Dynos, it cannot be dealt with by Bounscale.
  * Investigate the possibility of something other than the application, such as a DB server, being the bottleneck.
* If auto-scaling is performed where the load is not high, adjust the thresholds and optional indicators appropriately likewise.
-->

## テクニカルサポート

全てのBounscaleのサポートと実行時の問題は、[Heroku Support channels](support-channels)経由で送信するようにしてください。もし何か不確かなことがあったり、故障や機能不全を発見したりした場合は、私たちの[GitHubのプロジェクトページで](https://github.com/bounscale/bounscale/issues)イシューを上げてください。
<!-- All Bounscale support and runtime issues should be submitted via on of the [Heroku Support channels](support-channels). If you are not certain about something or find a malfunction, etc., please submit an issue on our [GitHub project page](https://github.com/bounscale/bounscale/issues). --> 