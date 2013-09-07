プラグインはデベロッパーに、機能やコマンドを追加しながら、Herokuのコマンドインターフェースの機能性を拡張させる事ことができます。
<!-- Plugins allow developers to extend the functionality of the Heroku command interface, adding commands or features. -->

    :::term
    === Plugins
    plugins                      # list installed plugins
    plugins:install <url>        # install the plugin from the specified git url
    plugins:uninstall <url/name> # remove the specified plugin
    plugins:update <url/name>    # update a plugin, if specified, or update all plugins


### プラグインのインストール

プラグインをインストールするために、プラグインのGitのURLを知っている必要があります。`heroku plugins:install`コマンドを使って、Gitのリポジトリを指定します : 
<!-- To install a plugin, you need to know the git url for the plugin.  Use the `heroku plugins:install` command, and specify the git repo: -->

    :::term
    $ heroku plugins:install git://github.com/ddollar/heroku-accounts.git

### プラグインの一覧表示

現在インストールされているプラグインの一覧を見るためには以下のコマンドを入力します : 
<!-- To see a list of currently installed plugins: -->

    :::term
    $ heroku plugins
    === Installed Plugins
    heroku-accounts
	
### プラグインの削除

    :::term
    $ heroku plugins:uninstall heroku-accounts

### プラグインの更新

インストールされている全てのプラグインを更新するためには、以下のコマンドを入力します : 
<!-- To update all installed plugins: -->

    :::term
    $ heroku plugins:update

特定のプラグインを更新するためには以下のようにします : 
<!-- To update a particular plugin: -->

    :::term
    $ heroku plugins:update heroku-accounts