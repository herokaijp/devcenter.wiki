`heroku app:rename`コマンドを使って、いつでもアプリケーションの名前を変更することができます。
例えば、"oldname"から"newname"へアプリの名前を変更する場合は、アプリのチェックアウト先を変更し、実行します : 
<!-- You can rename an app at any time with the `heroku apps:rename` command. For example,
to rename an app named "oldname" to "newname", change into the app's git
checkout and run: -->

    :::term
    $ heroku apps:rename newname
    http://newname.heroku.com/ | git@heroku.com:newname.git
    Git remote heroku updated

名前の変更は、新しいサブドメイン(`newname.heroku.com`)をすぐに利用可能な状態にし、代わりに古い名前
(`oldname.heroku.com`)を利用負荷にします。これは、カスタムドメインを使っている場合には問題にはならないでしょうが、
外部リンクは更新する必要が出てくることに注意してください。
<!-- Renaming an app will cause it to immediately become available at the new
subdomain (`newname.heroku.com`) and unavailable at the old name
(`oldname.heroku.com`).  This may not matter if you're using a custom domain
name, but be aware that any external links will need to be updated. -->

## チェックアウトなしでの名前の変更

明示的な`--app`引数を渡す事で、チェックアウトされたGitのディレクトリ外でも、アプリの名前を変更することができます : 
<!-- You can rename an app while outside a git checkout by passing an explicit `--app` argument: -->

    :::term
    $ heroku apps:rename newname --app oldname
    http://newname.heroku.com/ | git@heroku.com:newname.git

古い名前をさしている既存のGitのリモートを手動で更新する必要が出てくる事に注意してください。
<!-- Note that you will need to manually update any existing git remotes that point to the old name. -->

## Gitリモートの更新

もしあなたがチェックアウトされたGitのディレクトリの中から、アプリケーションの名前を変更するためにCLIを使っているなら、リモートは自動的に更新されます。もし、あなたがWebサイトから、もしくは別のディレクトリから名前の変更された場合、例えば参加している他の開発者など、この場合は更新を手動で行う必要があります : 
<!-- If you are using the CLI to rename an app from inside the Git checkout directory, your remote will be updated automatically. If you rename from the website or have other checkouts, such as those belonging to other developers, these will need to be updated manually:  -->

    :::term
    $ git remote rm heroku
    $ heroku git:remote -a newname

"newname" という部分を、renameコマンドで決めたアプリケーションの新しい名前に差し替えてください。
<!-- Replace "newname" with the new name of the app, as specified in the rename command. -->