The set of processes declared in your [Procfile](procfile) and run on the [dyno manifold](dynos#the_dyno_manifold) via `heroku ps:scale` are known as the [process formation](scaling).  These processes do the app's regular business (such as handling web requests and processing background jobs) as it runs.  But when you wish to do one-off administrative or maintenance tasks for the app, you'll want to spin up a dyno running a one-off process using the `heroku run` command. 

[Procfile](procfile)内で宣言され、`heroku ps:scale`を実行することで、[dyno manifold](dynos#the_dyno_manifold)上で、
実行されるプロセスのセットは、[プロセスの編成](scaling)として知られています。これらのプロセスは、実行時に
アプリケーションの通常の仕事（webリクエストのハンドリングとバックグラウンド処理のプロセシングのような）を行います。
ですが、一度限りのアドミニプロセスを実行したり、アプリケーションのメンテナンスタスクを実行したいと思うことが
あるでしょう。その時、dynoをスピンアップしたいと思うことでしょう。`heroku run`コマンドを使う、一度限りのプロセスを実行させながら。



一度限りのプロセス（One-off processes）
-----------------

After you push your application to Heroku, the [slug compiler](slug-compiler) generates a slug  containing the application. The application may contain many components, including a web server, a console application, and scripts to initialize the database. While the web process would be defined as a process type in the [Procfile](procfile) and managed by the platform, the console and script would only be executed when needed.  These are one-off processes.

Herokuへアプリケーションをプッシュした後、[slug compiler](slug-compiler)は、アプリケーションを含んだslugをジェネレートします。アプリケーションは、webサーバー、コンソール用のアプリケーション、データベースをイニシャライズするためのスクリプトと言った多くのコンポーネントを含んでいます。webプロセスが、[Procfile](procfile)内にプロセスタイプとして定義され、プラットフォームによりマネージされる一方、コンソールとスクリプトは、必要な時にのみ実行されます。これらが、一度限りのプロセス（One-off processes）となります。

<p class="note" markdown="1">
Any time spent executing a one-off dynos will contribute to usage and [may be charged](usage-and-billing#oneoff-processes) just like any other dyno.

一度限りのdynoを実行した時は、いつでも、使用にコントリビュートし、その他のdynoと同じように[課金される](usage-and-billing#oneoff-processes) 可能性があります。

</p>

Formation dynos vs. one-off dynos
----------------------------------------------------

One-off processes execute within a dyno, exactly like the app's web, worker, and other formation processes.  They get all the benefits of [dyno isolation](dynos#isolation_and_security).  

Each dyno has its own ephemeral filesystem, not shared with any other dyno, that is discarded as soon as you disconnect.  This filesystem is populated with the slug archive - so one-off processes can make full use of anything deployed in the application.

There are four differences between dynos running one-off processes (one-off dynos) with `heroku run` and formation dynos run with `heroku ps:scale`:

* One-off dynos run attached to your terminal, with a character-by-character TCP connection for `STDIN` and `STDOUT`.  This allows you to use interactive processes like a console.  Since `STDOUT` is going to your terminal, the only thing recorded in the app's logs is the startup and shutdown of the dyno.
* One-off dynos terminate as soon as you press Ctrl-C or otherwise disconnect in your local terminal.  One-off dynos never automatically restart, whether the process ends on its own or whether you manually disconnect.
* One-off dynos are named in the scheme `run.N` rather than the scheme `worker.N`.
* One-off dynos can never receive HTTP traffic, since the routing mesh only routes traffic to processes named `web.N`.

Other than these differences, the dyno manifold makes no other distinction between one-off dynos and formation dynos.

An example one-off process
-------------------------

Dynos running one-off processes are created using `heroku run`.  To see one-off processes in action, execute the `bash` command, available in all applications deployed to Heroku:

    :::term
    $ heroku run bash
    Running bash attached to terminal... up, run.1
    ~ $
	
At this point you have a dyno running a one-off process, and the process is executing the `bash` command - which provides a shell environment that can be used to explore the file system and process.

Interact with the shell and list all the files that you deployed:

	:::term
	~ $ ls
	Procfile project.clj src bin ...
	
If you had a batch file in the `bin` directory, you can simply execute it, just as you can many other unix commands:

	:::term
	~ $ echo "Hi there"
	Hi there
	~ $ pwd
	/app
	~ $ bin/do-work

Remove a few files, and exit:
	
        :::term    
	~ $ rm Procfile project.clj
	~ $ exit
	
Because each dyno is populated with its own copy of the slug-archive, the deleted files won't change your running application.  

One-off process execution syntax
-------------------------

`heroku run` takes two types of parameters - you can either supply the command to execute, or a process type that is present in your application's [Procfile](procfile).

If you supply a command, either a script or other executable available to your application, then it will be executed as a one-off process, together with any additional arguments.  For example, to  execute the Python interpreter with a file `dowork.py` supplied as an argument, then execute `heroku run python dowork.py`.

If you instead supply a process type, as declared in a `Procfile`, then the definition of the process type will be substituted, and executed together with any additional arguments.  For example, given the following `Procfile`:

    myworker:  python dowork.py

Executing `heroku run myworker 42` will run `python dowork.py 42` as a one-off process.

Types of one-off processes
---------------------

Some types of one-off processes include:

* Initialising databases or running database migrations.  (e.g. `rake db:migrate` or `node migrate.js migrate`)
* Running a console (also known as a REPL shell) to run arbitrary code or inspect the app's models against the live database.  (e.g. `rails console`, `irb`, or `node`)
* One-time scripts committed into the app's repo (e.g. `ruby scripts/fix_bad_records.rb` or `node tally_results.js`).

In your local environment, you invoke these one-off processes by a direct shell command inside the app's checkout directory.  For example:

<div class="callout" markdown="1">To pass command line flags to the command being executed, you can quote the entire string to be executed to avoid the Heroku CLI processing the flags: `heroku run "rake --help"`</div>

    :::term
    $ rake db:migrate
    (in /Users/adam/widgets)
    ==  CreateWidgets: migrating ==================================================
    -- create_table(:widgets)
       -> 0.0040s
    ==  CreateWidgets: migrated (0.0041s) =========================================

You can do the exact same thing, but run against your latest Heroku release out on the dyno manifold, by prefixing your command with `heroku run`:

    :::term
    $ heroku run rake db:migrate
    (in /app)
    Migrating to CreateWidgets (20110204210157)
    ==  CreateWidgets: migrating ==================================================
    -- create_table(:widgets)
       -> 0.0497s
    ==  CreateWidgets: migrated (0.0498s) =========================================

Likewise, if you can run a console in your local environment by executing a command, as you can with Rails and `rails console` command:

    :::term
    $ rails console
    Loading development environment (Rails 3.0.3)
    ruby-1.9.2-p136 :001 > Widget.create :name => 'Test'
     => #<Widget id: 1, name: "Test", size: nil, created_at: "2011-05-31 02:36:39", updated_at: "2011-05-31 02:36:39">

Running the same command against your deployed Heroku app will execute it, and attach it to your terminal:

    :::term
    $ heroku run rails console
    Running rails console attached to terminal... up, run.2
    Loading production environment (Rails 3.0.3)
    irb(main):001:0> Widget.create :name => 'Test'
    => #<Widget id: 1, name: "Test", size: nil, created_at: "2011-05-31 02:37:51", updated_at: "2011-05-31 02:37:51">
		
## Running tasks in background

You can run a process in the background using `heroku run:detached`. Unlike `heroku run`, these processes will send their output to your logs instead of your console window. You can use `heroku logs` to view the output from these commands:

    :::term
    $ heroku run:detached rake db:migrate
    Running rake db:migrate... up, run.2
    Use 'heroku logs -p run.2' to view the log output.

## Stopping running processes

You can check your current running processes using `heroku ps`:

    :::term
    $ heroku ps
    === web: `bundle exec thin start -p $PORT -e production`
    web.1: up for 8h
    web.2: up for 3m

    === worker: `bundle exec stalk worker.rb`
    worker.1: up for 1m

If you wish to stop a running process, use `heroku ps:stop` with the name of the process you want to stop and its host dyno will be terminated.

    :::term
    $ heroku ps:stop run.1
    Stopping run.1 process... done

<div class="callout" markdown="1">It is possible to trap `SIGHUP` and cause your dyno to continue running even when the connection is closed. Run `man signal` for more information.</div>

Connections to one-off dynos will be closed after one hour of inactivity (in both input and output). When the connection is closed, the dyno will be sent `SIGHUP`. This idle timeout helps prevent unintended charges from leaving interactive console sessions open and unused.

## Troubleshooting

### Timeout awaiting process

The `heroku run` process opens a connection to Heroku on port 5000. If your local network or ISP is blocking port 5000, or you are experiencing a connectivity issue, you will see an error similar to:

    :::term
    $ heroku run rails console
    Running rails console attached to terminal... 
    Timeout awaiting process

You can test your connection to Heroku by trying to connect directly to port 5000 by using telnet to `rendezvous.runtime.heroku.com`. A successful session will look like this:

    :::term
    $ telnet rendezvous.runtime.heroku.com 5000
    Trying 50.19.103.36...
    Connected to ec2-50-19-103-36.compute-1.amazonaws.com.
    Escape character is '^]'. 

If you do not get this output, your computer is being blocked from accessing our services. We recommend contacting your IT department, ISP, or firewall manufacturer to move forward with this issue.

## SSH access

Since your app is spread across many dynos in the [dyno manifold](dynos#the-dyno-manifold), there is no single place to SSH into. You deploy and manage apps, not servers.

You can invoke a shell as a one-off process:

    :::term
    $ heroku run bash

However, there is little to be gained from doing so.  The filesystem is [ephemeral](dynos#ephemeral-filesystem), and the dyno itself will only live as long as your console session.

When you find yourself wanting SSH access, instead try using tools that properly accounts for Heroku's distributed environment, such as the [heroku command line tool](heroku-command) and one-off processes.