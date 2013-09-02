`heroku help`を実行すると、使い方の概要が表示されます : 
<!-- Running `heroku help` displays a usage summary: -->

    :::term
    $ heroku help
    Usage: heroku COMMAND [--app APP] [command-specific-options]

    Primary help topics, type "heroku help TOPIC" for more details:

      addons    # manage addon resources
      apps      # manage apps (create, destroy)
      auth      # authentication (login, logout)
      config    # manage app config vars
      domains   # manage custom domains
      logs      # display logs for an app
      ps        # manage processes (dynos, workers)
      releases  # view release history of an app
      run       # run one-off commands (console, rake)
      sharing   # manage collaborators on an app

    Additional topics:

      account      # manage heroku account options
      db           # manage the database for an app
      drains       # display syslog drains for an app
      help         # list commands and display help
      keys         # manage authentication keys
      maintenance  # toggle maintenance mode
      pg           # manage heroku postgresql databases
      pgbackups    # manage backups of heroku postgresql databases
      plugins      # manage plugins to the heroku gem
      ssl          # manage ssl certificates for an app
      stack        # manage the stack for an app
      status       # check status of Heroku platform
      update       # update the heroku client
      version      # display version

コマンドは２種類に分かれています。一般コマンドとアプリケーションコマンドです。
<!-- The commands are divided into two types: general commands and app commands. -->

### 一般コマンド

一般コマンドはあなたのHerokuアカウント上の全体での指示となり、特定のアプリケーションを指定するものではありません。
例えば、あなたが作ったアプリケーションやコラボレータをリストすることがあります : 

    :::term
    $ heroku apps
    example
    collabapp                 owner@example.org
    example2

### アプリケーションコマンド

アプリケーションコマンドはアプリケーションのローカルのGitのワーキングコピーの中で実行されるものです。
アプリの名前は、現在のワーキングコピー用のGitリモートをスキャンすることで、自動的に検出されます。
そのため、どのアプリケーションに指示を出すのかは明示する必要がありません。例えば、`heroku apps:info`コマンドは
ワーキングコピーのなかで特別な引数をなしに実行することができます。: 
<!-- App commands are typically executed from within an app's local git working copy.
The app name is automatically detected by scanning the git remotes for the
current working copy, so you don't have to specify which app to operate on
explicitly. For example, the `heroku apps:info` command can be executed without any
arguments inside the working copy: -->

    :::term
    $ cd example
    $ heroku apps:info
    === example
    Git Repo:       git@heroku.com:example.git
    Owner:          you@example.org
    Repo size:      960k
    Slug size:      512k
    Stack:          cedar
    Web URL:        http://example.heroku.com/

もしあなたが複数のHerokuリモートをもっているか、ローカルのワーキングコビー外でコマンドを実行したい場合は
以下のように明示的にアプリケーションの名前を指定する事が出来ます : 
<!-- If you have multiple heroku remotes or want to execute an app command outside of
a local working copy, you can specify an explicit app name as follows: --> 

    :::term
    $ heroku apps:info --app example

### HTTPプロキシの使用

もし、あなたが外部のHTTP/HTTPSサービスと接続するためにプロキシを使う必要があるファイアウォールの中にいる場合、
`heroku`コマンドを実行する前に、`HTTP_PROXY`や`HTTPS_PROXY`環境変数を設定することができます。
<!-- If you're behind a firewall that requires use of a proxy to connect with external HTTP/HTTPS services, 
you can set the `HTTP_PROXY` or `HTTPS_PROXY` environment variables before running the `heroku` command. -->
