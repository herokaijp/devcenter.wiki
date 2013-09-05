アプリケーションはHerokuに置いて、構造の基本的な単位です。それぞれのアプリケーションで配置するアドオンの組み合わせと関連づけることができます。
<!-- The app is the fundamental unit of organization on Heroku. Each app can be associated with its own set of provisioned add-ons. -->

### 名前付きのアプリの作成

<div class="callout" markdown="1">
アプリケーションの作成後、[デプロイの為にgit push](git)と[コラボレータを追加して](sharing)、他の人が変更をデプロイできるようにしたくなるでしょう。
</div>
<!-- div class="callout" markdown="1">After creating an app, you will probably want to [git push to
deploy](git) and [add collaborators](sharing) so that others can deploy
changes as well.</div -->>

"example"という名前のアプリケーションを作成するには、[Heroku Toolbeltをインストールして](http://toolbelt.heroku.com)以下のコマンドを実行してください : 
<!-- To create a new app named "example", [install the Heroku Toolbelt](http://toolbelt.heroku.com) and run the following command: -->

    :::term
    $ heroku apps:create example
    Creating example... done, stack is cedar
    http://example.herokuapp.com/ | git@heroku.com:example.git

コマンドの出力は、`http://example.herokuapp.com`で利用可能になることを示しています。
二つ目のURL、`git@heroku.com:example.git`はリモートのgitリポジトリのURLです。
デフォルトで、`heroku create` コマンドは自動でこのURLに対し"heroku"という名前のGitリモートを追加します。
<!-- The command's output shows that the app will be available at
`http://example.herokuapp.com`. The second URL, `git@heroku.com:example.git`,
is the remote git repository URL; by default, the `heroku create` command automatically
adds a git remote named "heroku" pointing at this URL. -->

### 名前なしのアプリの作成

アプリ名の引数である("example")はオプションです。もし明示的にアプリ名を指定しないと、ランダムに名前が生成されます。
<!-- The app name argument ("example") is optional. If no app name is specified, a random name will be generated. -->

    :::term
    $ heroku apps:create
    Created http://mystic-wind-83.herokuapp.com/ | git@heroku.com:mystic-wind-83.git

Herokuのアプリケーション名はグローバルな名前空間内にあるため、"blog"や"wiki"のような一般的な名前は既に取られていることが想像できるでしょう。
デフォルトの名前でとりあえず始めて、後で [アプリケーションの名前を変更する](renaming-apps) のも良いかもしれません。
<!-- Since Heroku app names are in a global namespace, you can expect that common names, like "blog" or "wiki", 
will already be taken. It's often easier to start with a default name and [rename the app](renaming-apps) later.  -->

### ウェルカムページ

一度あなたのアプリが作られたら、コードがデプロイされるまで、Herokuは訪問者に対して同じウェルカムページを表示します。このページは、アプリケーションがまだ実行されていない事を示すために、502のステータスコードと一緒に配信されます。
<!-- Once your new app is created, before any code has been deployed, Heroku will display a generic welcome message to its visitors. This page is served with HTTP status code 502 to indicate that the app is not yet running -->