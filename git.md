Gitはパワフルなリビジョン管理システムです。
また、Herokuへアプリケーションをデプロイするための基本的な手段でもあります。
Herokuへコードをデプロイするために、Gitの達人になる必要はありませんが、
ソースコードをマネージするための素晴らしいツールの基礎を学ぶことの価値に気がつくことでしょう。

Gitでアプリケーションをトラッキングする
------------------------

<div class="callout" markdown="1">
Herokuは、アプリケーションがリポジトリのルートに構成されることを期待しています。もし、アプリケーションがリポジトリの
サブディレクトリにある場合、Herokuへプッシュしても機能しないでしょう。
</div>

Herokuへアプリケーションをプッシュする前に、ローカルのGitリポジトリをイニシャライズし、
ファイルをコミットする必要があります。例えば、もしアプリケーションがmyappというディレクトリにあった場合、
そのディレクトリへ新規リポジトリを作成します。

    :::term
    $ cd myapp
    $ git init
    Initialized empty Git repository in .git/
    $ git add .
    $ git commit -m "my first commit"
    Created initial commit 5df2d09: my first commit
     44 files changed, 8393 insertions(+), 0 deletions(-)
     create mode 100644 README
     create mode 100644 Procfile
     create mode 100644 app/controllers/source_file
    ...

これがローカルのリポジトリとなり、`.git`ディレクトリの中に帰属します。
この段階では、何かがどこかへ送られるようなことはありません。
そのため、Herokuへコードをデプロイするために、リモートのリポジトリを作成し、プッシュする必要があります。

Herokuのリモートリポジトリを作成する
-----------------

[Gitリモート](http://progit.org/book/ch2-5.html)は、リモートリポジトリへの参照です。
これらをいくつも管理することが出来ますが、今回は、Herokuへのリモートにフォーカスしてみたいと思います。
`heroku create`コマンドは、Heroku上に新規のアプリケーションを作成します。
その際、アプリケーションのソースを受信するために使われるGitリモートも実行されます。

    :::term
    $ heroku create
    Creating falling-wind-1624... done, stack is cedar
    http://falling-wind-1624.herokuapp.com/ | git@heroku.com:falling-wind-1624.git
    Git remote heroku added

ローカルのGit設定内で、リモートリポジトリを確認することも可能です。:

    :::term
    $ git remote -v
    heroku     git@heroku.com:falling-wind-1624.git (fetch)
    heroku     git@heroku.com:falling-wind-1624.git (push)

You can also take an existing Git repo and add a remote using the git URL provided
when you created your app.  You may need to do this to associate a Git repo with an existing application.  The `heroku git:remote` command will add this remote for you based on your applications git url.

既存のGitリポジトリをテイクし、リモートをアドすることも出来ます。
アプリケーションをクリエートした際に、与えられるGitのURLを使うことで。
これを実行する必要があります。Gitリポと実存するアプリケーションを連携させるためにも。
`heroku git:remote`コマンドは、このリモートをアプリケーションのGit URLへ
リモートを追加します。


    :::term
    $ heroku git:remote -a falling-wind-1624
    Git remote heroku added.

The remote is named `heroku` in this example, but you can name the remote
anything you want by passing `-r other_remote_name`.  You may find it easier to follow the examples if you stick to using the `heroku` remote rather than using one with a different name.

この例では、リモートを`heroku`と命名していますが、`-r other_remote_name`を実行することで、
リモートの名称を好きなように変更することが出来ます。異なる名称を使ってリモートを実行するより、
`heroku`を使ってリモートすることに慣れているのであれば、この例の通り実行する方が易しく感じると思います。


There is one special remote name: `origin`, which is the default for pushes.
Using origin as the remote name will allow you to type just `git push` instead
of `git push heroku`, but we recommend using an explicitly named remote.

1つだけ特別なリモート名：`origin`が存在します。プッシュ時のデフォルト値となります。
`origin`をリモート名として使うことで、`git push heroku`の代わりに、`git push`とだけ
タイプすることが許可されます。ですが、我々としては、明示的にリモート名を指定することを推奨しています。


Deploying code
コードをディプロイする
--------------

Your Heroku app starts with a blank repository - it has no branches and no
code. So the first time you deploy, you'll need to specify a remote branch to
push to:

アプリケーションを作成した当初は、空のリポジトリから始まることでしょう。つまり、ブランチやコードが存在しない状態です。
最初のデプロイでは、リモートのブランチをプッシュする先を明示する必要があります。

    :::term
    $ git push heroku master
    updating 'refs/heads/master'
    ...

This will push your code to the heroku remote, created earlier.  Branches pushed to Heroku other than `master` will be ignored by this command.  If you're
working out of another branch locally, you can either merge to master before
pushing, or specify that you want to push your local branch to a remote master.
To push a branch other than master, use this syntax:

このコマンドは、コードを初期段階で作成されたHerokuのリモートへプッシュすることとなります。
Herokuへプッシュされる`master`以外のブランチは、このコマンドではプッシュの対象外となり、無視されます。
ローカルで別ブランチで作業中であれば、Herokuへプッシュする前にマージすること出来ますし、
ローカルのブランチを明示的にリモートの`master`へプッシュすることも出来ます。
`master`以外のブランチをプッシュするためには、この構文をお使い下さい。:

    :::term
    $ git push heroku yourbranch:master

<div class="note" markdown="1">
Applications that rely on git submodules are supported, in addition to many other [dependency resolution strategies](https://devcenter.heroku.com/articles/git-submodules).

その他多くの[依存を解決する戦略](https://devcenter.heroku.com/articles/git-submodules)に加えて、
git submoduleを使用しているアプリケーションに関しても、サポートされています。

</div>

Multiple remotes and environments
複数のリモートと環境
------------------------------

The same techniques used to deploy to production can be used to deploy a development branch of your application to a staging application on Heroku, as described in [Managing Multiple Environments for an App](multiple-environments).

開発用ブランチをHeroku上のステージングのアプリケーションへデプロイする際に使われる技術と同じものが、
プロダクション環境へのデプロイ時に使用されます。
詳細は、[アプリケーションの複数環境を管理する](multiple-environments)にあります。


Using subversion or other revision control systems
Subversionやその他リビジョン管理システムを使う
--------------------------------------------------

What if you're already using Subversion or another revision control system to
track your source code? Although we believe that Git is one of the best choices
available for revision control, you don't need to stop using your current
revision control system. Git can be purely a deployment mechanism, existing
side-by-side with your other tool.

ソースコードをトラックするのに、既にSubversionやその他リビジョン管理システムをお使いでしたら、
どうすれば良いでしょうか？我々は、リビジョン管理としてGitがベストな選択肢であることを
信じてやみませんが、現在使用しているリビジョン管理システムの使用を止める必要はありません。
Gitは純粋にデプロイのメカニズムとなりうるだけで、その他ツールと共存しています。

<div class="callout" markdown="1">
You can learn much more about `.gitignore` in [our article on the topic](gitignore).
`.gitignore`については、[この記事](gitignore)でより詳しく学ぶことが出来ます。
</div>

For example, if you are using Subversion, initialize your Git repo as described above. Then, add a `.gitignore` file to tell Git to ignore your Subversion directories.

例えば、仮にSubversionをお使いでしたら、上で書いたようにGitのリポジトリをイニシャライズして下さい。
その後で、Subversionのディレクトリを無視するよう`.gitignore`ファイルへその内容を追加して下さい。

    :::term
    $ git init
    $ echo .svn > .gitignore
    $ git add .
    $ git commit -m "using git for heroku deployment"

Now tell Subversion to ignore Git:
次に、Gitを無視するようSubversionに伝えて下さい。:

    :::term
    $ svn propset svn:ignore .git .
    property 'svn:ignore' set on '.'
    $ svn commit -m "ignoring git folder (git is used for heroku deployment)"

<div class="callout" markdown="1">
The `-f` (force flag) is recommended in order to avoid conflicts with other developers' pushes. Since you are not using Git for your revision control, but as a transport only, using the force flag is a reasonable practice.

他の開発者のプッシュとの競合を避けるために、`-f` (force flag)の使用が推奨されています。
転送することが目的で、リビジョン管理としてGitを使っていないのであれば、`-f` (force flag)の使用は、
合理的なやり方でしょう。
</div>

Each time you wish to deploy to Heroku:
Herokuへデプロイしたい時はいつでも、下記のように実行します。:

    :::term
    $ git add -A
    $ git commit -m "commit for deploy to heroku"
    ...

    $ git push -f heroku


Additional resources
その他参考資料
--------

* [Git on Rails](http://railscasts.com/episodes/96) shows common conventions
   for using Git to track Rails apps.

* [Git on Rails](http://railscasts.com/episodes/96)は、Railsアプリケーションを
　トラックする上で、Gitを使う場合の一般的な使用方法を説明しています。

* Git cheat sheets for [web](http://cheat.errtheblog.com/s/git) and
   [print](https://na1.salesforce.com/help/doc/en/salesforce_git_developer_cheatsheet.pdf) consumption.

* [web上](http://cheat.errtheblog.com/s/git)にあるGitのチートシートと
   [紙媒体](https://na1.salesforce.com/help/doc/en/salesforce_git_developer_cheatsheet.pdf)

* [Git - SVN Crash Course](http://git.or.cz/course/svn.html)

* [Pro Git](http://progit.org/book/) and [The Git Community Book](http://book.git-scm.com/) are great books covering all of Git.

* [Pro Git](http://progit.org/book/) と [The Git Community Book](http://book.git-scm.com/) は、
Gitの全てをカバーしている素晴らしい本です。