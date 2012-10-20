これまで、SaaS（Software-as-a-service）のアプリは稼働し続けるために、アプリがアクティブな開発環境にあろうとなかろうと、常時メンテナスが必要な昔ながらのサーバーベース環境へディプロイされて来ました。ですが、Herokuのプラットフォームは、耐摩耗性です。


摩耗はアプリにとって問題です
-------------------------

アプリケーションを構築し、稼働させるためにどこかのサーバー上でセットアップを行った後、数ヶ月経過してから確認するとダウンしていることに気付いたことがある方なら誰でも、この摩耗の問題には慣れたものでしょう。エントロピー（無秩序）の力により、以下のような稼働中のアプリケーションが影響を受けます。:

* OSのアップグレード、kernelのパッチ、セキュリティに関する脆弱性を修正したインフラ用ソフトウェア（例：Apache, MySQL, ssh, OpenSSL）のアップデート
* ログファイルにより一杯になったサーバーのディスク
* 誰かがログインし、再起動する必要のある、クラッシュまたはスタックした1つ以上のプロセス
* 基礎となるハードウェアの故障で、1つ以上のサーバーがダウンする原因となり、アプリケーションもそれに引っ張られるような場合

このような影響度とエントロピー（無秩序）の力のようなものは、"bit rot"、または、"[software erosion](http://en.wikipedia.org/wiki/Software_erosion)"として知られています。

Heroku is erosion-resistant
---------------------------

In contrast to traditional server-based environments, the Heroku platform is built to be **erosion-resistant**.

The [dyno manifold](dynos#the_dyno_manifold) keeps your app's [process formation](scaling#process_formation) running without any manual intervention.  It restarts crashed processes automatically, and moves your dynos to new locations automatically and instantly whenever a failure in the underlying hardware occurs.

Heroku's ops team keeps the underlying operating system kernel and other components up-to-date with the latest security patches.  This is handled without any impact to running dynos except for a restart, which happens automatically and silently behind the scenes.

Databases running on [Heroku's PostgreSQL service](http://devcenter.heroku.com/articles/heroku-postgresql) are fully managed and monitored.  Hardware failures are handled completely by the Heroku PostgreSQL team and require no intervention from the app owner.