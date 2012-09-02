<div class="callout" markdown="1">
<a href="http://heroku.com/how">How it Works</a>を参照して下さい。 Herokuのアーキテクチャについて、
また、dynoがどのようにプラットフォームにフィットするかを図で紹介しています。
</div>

Herokuの構造における基本単位であるdynoとは、ユーザーが指定した単一コマンドを実行する軽量のコンテナのことです。
dynoは、バーチャル化されたUnixのコンテナと考えることも出来ます。---そのコンテナにおける初期環境があれば、
意味をなす全てのコマンドを実行することが出来ます（我々は[Cedar stack](cedar)で、それを提供しています）。
また[slug](slug-compiler)（実装したコードとランタイム言語のベースとなる）においても同様です。

コマンドは、webプロセス、ワーカープロセス（定時のジョブと待ち行列システムのような）、そしてアプリの[Procfile](procfile)内で
宣言されたいかなるプロセスタイプを含むdynoの範囲内で実行されます。
[一度限りのアドミニプロセス](oneoff-admin-ps)も、同様にdynoの範囲内で実行されます。

## 特徴

* **柔軟性とスケール:** アプリに割り当てられたdynoは、いついかなる時でも、増やすこと、減らすことが可能です。
より詳しく知りたい場合は、[dynoのスケーリング](scaling)を読んで下さい。

* **賢いルーティング:** [routing mesh](http-routing)は、webプロセス(web dynos)を実行する全てのdynoの場所を追跡し、
それに応じて、HTTPのトラフィックをルーティングします。

* **プロセスの管理:** 常駐プロセスは、レスポンスをモニターされます。おかしな動きをしているプロセスのdynoは取り払われ、
新たなdynoがローンチされます。

* **ディストリビューションと冗長:** dynoは、dyno manifoldとして知られている柔軟な実行環境にディストリビュートされます。
2つのweb dynoを設定したアプリでは、2つのwebプロセスをホストすると期待するかもしれませんが、それぞれのプロセスは、
物理的に異なるロケーションで実行されています。基礎的なインフラが、あなたのサイトを正常動作させることに失敗した場合でも、
たった2つのdynoを設定しておくことで、どちらかのdynoが同等の処理を行うため、冗長化を行えます。

* **分離:** 各dynoは、セキュリティ、リソースの保証、全体的な堅牢性といった多くの恩恵を受けたバーチャル化された
コンテナ内で、完全に分離されています。

## メモリの動作

各dynoへは、オペレートするために512MBのメモリーが割り当てられています。多くのアプリケーションがこのサイズで快適にフィットする
でしょう。ですので、開発者としてメモリーのことを心配する必要は全くありません。

いくつかのケースでは、dynoの常駐プロセスが、512MBに達する、もしくは超過するかもしれません。原因として典型的なのが、
アプリケーション内の[メモリリーク](http://www.ibm.com/developerworks/java/library/j-leaks/)です。
このようなケースの場合、メモリのプロファイリングとして、Rubyであれば、[Oink](https://github.com/noahd1/oink)、
Pythonであれば、[Heapy](http://guppy-pe.sourceforge.net/#Heapy)のようなツールを、
原因の追求、フィックスするために使いたいと思うことでしょう。

512MBのメモリ使用を越えたプロセスを有するdynoは、[ログ](logging)内で、[R14のエラー](http://devcenter.heroku.com/articles/error-codes#r14__memory_quota_exceeded)として認識されます。
このエラーは、プロセスを終わらせるようなことはしませんが、512MB以上使われるメモリが、実質的にdynoのパフォーマンスを
劣化させるスワップへと移送され、悪化したアプリケーションの状態であることを警告します。

もし、メモリの使用サイズが割当量の3倍(512MB x 3 = 1.5GB)に達するまで増大し続けたら、
dyno manifoldは、[R15のエラー](http://devcenter.heroku.com/articles/error-codes#r15__memory_quota_vastly_exceeded)を返し、dynoを再起動させるでしょう。

## dyno manifold

dyno manifoldとは、分散型で、フォールトトレラントで、かつ水平にスケール可能な実行環境を
あたなのアプリケーションのdynoへ提供するもののことです。
dyno manifoldは、[プロセスモデル](process-model)を経由し、完全に無干渉かつメンテナンスフリーな流儀で
ほぼ無限に広がるプログラムの数と多様性を管理します。

### 自動再起動

新たなコードをディプロイしたり、[設定変数](config-vars)を変更したり、もしくは[アドオン](managing-add-ons)を変更したり
することで、新たな[リリース版](releases)をクリエートした時はいつでも、dyno manifoldが、アプリの全dynoを再起動させます。
1つのターミナル内でコードをプッシュ中、または設定変数を変更中に、別のターミナル内で、`watch heroku ps`コマンドを実行することで、
この再起動が起こるのをリアルタイムに確認することが出来ます。

dynoは少なくとも一日一回、または、dyno manifoldが基礎となるハードウェアに障害を見つけ、
dynoを物理的に新たなロケーションへ移す必要が発生した時はいつでも、循環が行われます。
これらの動作は両方とも、定期的に、透明な形で自動的に行われ、[アプリケーションログ](logging)へ追記されます。


### Dyno idling

<p class="callout" markdown="1">If your app has only a single web dyno running, it will idle out - irrespective of the number of worker dynos. You have to have more than one **web** dyno to prevent idling.</p>

Apps that have scaled the number of web dynos (dynos running the `web` [process type](process-model#process_types_vs_processes)) so that only a single web dyno is running, will have that web dyno idled out after one hour of inactivity.  When this happens, you'll see the following in your [logs](logging):

    2011-05-30T19:11:09+00:00 heroku[web.1]: Idling
    2011-05-30T19:11:17+00:00 heroku[web.1]: Stopping process with SIGTERM

When you access the app in your web browser or by some other means of sending an HTTP request, the [routing mesh](http-routing) will signal the dyno manifold to unidle (or "wake up") your dyno to run the `web` process type:

    2011-05-30T22:17:43+00:00 heroku[web.1]: Unidling
    2011-05-30T22:17:43+00:00 heroku[web.1]: State changed from created to starting

This causes a few second delay for this first request.  Subsequent requests will perform normally.

Apps that have more than 1 web dyno running are never idled out. Workers dynos are never idled out.

### Crashes

If a dyno's resident process crashes, either during start-up or during regular operation, the dyno manifold will immediately attempt to restart the dyno.  If it crashes again, it will be subject to a ten-minute cooldown period until it restarts.  (You can always manually restart it with the `heroku restart` command.)

<div class="note" markdown="1">
Read more about the dyno manifold's crash [restart policy.](ps#process_restarts)
</div>

## Redundancy

Applications with multiple running dynos will be more redundant against failure. If some dynos are lost, the application can continue to process requests while the missing dynos are replaced. Typically, lost dynos are replaced immediately, but in the case of a catastrophic failure, it can take some time.

## Isolation and security

Dynos execute in complete isolation from one another, even when on the same physical infrastructure. This includes both dynos in the [process formation](http://devcenter.heroku.com/articles/scaling#process_formation) and dynos run as [one-off admin processes](http://devcenter.heroku.com/articles/process-model#oneoff_admin_processes) with `heroku run`. This provides complete protection from other application processes, or even system-level processes, consuming all available resources and rednering your application un-manageable.

### Technologies

The dyno manifold uses a variety of technologies to enforce strict dyno isolation, most notably [LXC](http://lxc.sourceforge.net/) for subvirtualized resource and process table isolation, independent filesystem namespaces, and the `pivot_root` syscall for filesystem isolation.  These technologies ensure security and guarantee resources such as CPU and memory in Heroku's multi-tenant environment.

### Ephemeral filesystem

Each dyno gets its own ephemeral filesystem, with a fresh copy of the most recently deployed code.  During the dyno's lifetime its running processes can use the filesystem as a temporary scratchpad, but no files that are written are visible to processes in any other dyno and any files written will be discarded the moment the dyno is stopped or restarted.

### IP addresses

When running multiple dynos, apps are distributed across several nodes in the dyno manifold.  Access and routing to individual dynos is always controlled by the [routing mesh](http-routing), and goes through Heroku's [public IPs](what-ip-addresses-should-i-use-to-point-my-custom-domain-to-heroku).

As a result, dynos don't have static IP addresses.  While you can never access a dyno directly by IP, it is possible to originate outgoing requests directly from a dyno. However, do not count on the dyno's IP being static. We actively monitor our grid, and frequently move dynos around to ensure optimal reliability and performance.