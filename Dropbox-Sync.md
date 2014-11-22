>警告
>この記事は、[beta版機能](heroku-beta-features)の記載となります。正式版に先行してのリリースとなるので、機能が変更となる可能性があります。

Dropbox Syncは、Herokuのbeta版機能となります。DropboxとHerokuのアカウントをリンクさせることで、DropboxフォルダのコンテンツをHerokuへデプロイすることが可能となります。

## Dropbox Syncのセットアップ

Dropbox Syncのセットアップとデプロイ機能は、Herokuダッシュボードの各アプリの「Code」タブで利用可能です。

![リンクされていないアプリ](https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/396-original.jpg 'リンクされていないアプリ')

リンクを行っていない場合、Dropboxは、あなたのDropboxアカウントの `Dropbox/Apps/Heroku`フォルダへアクセスを行えるよう求めて来ます。

![Dropboxへのリンク](https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/397-original.jpg 'Dropboxへのリンク')

あなたがアクセスを許可すると、`Dropbox/Apps/Heroku/app-name`フォルダが作成されます。もし、既にHerokuのリポジトリにコードが管理されている場合（git pushまたはHerokuボタンでデプロイ済みの場合）、HerokuはそのコードをDropboxのフォルダへ格納します。

![Dropboxへリンクされた状態](https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/398-original.jpg 'Dropboxへリンクされた状態')

> 注意：
> リンクを行っても、あなたの端末にフォルダが作成されない場合、[Selective Sync](https://www.dropbox.com/en/help/175)の設定が無効となっていないかを確認してみて下さい。

ここまでの設定を行えば、Dropboxの各アプリフォルダへファイルの追加や編集が行えます。

## デプロイ

変更したコードをデプロイする準備が整いましたら、ダッシュボード内の入力欄に、今回の変更点に関する短い説明を入力し、「Deploy」ボタンを押します。入力した文章は、コミットメッセージとして扱われ、共同で作業している人達（そして将来のあなた自身）へ変更点を伝えるのに役立ちます。

変更したコードをデプロイしたい場合、Herokuダッシュボードから「Deploy」ボタンを押す必要があります。変更点が自動的に同期されることはありません。

ダッシュボードにリリースの進行状況が表示されます。全てのリリース状況が、各アプリ内にある「Activity」タブにて追跡可能となります。

> 注意：
> Dropbox内のどのフォルダからでもデプロイ出来るわけではありません。Herokuが作成した`Dropbox/Apps/Heroku`フォルダのみが有効となります。既存のコードに関しては、まずはHerokuとDropboxをリンクさせ、HerokuがDropbox内に`Dropbox/Apps/Heroku`フォルダを作成するのを待って下さい。フォルダが作成された後、そのフォルダへ既存のコードを移動させるなり、コピーするなりして下さい。

## Collaboration

Dropbox Sync is integrated with the [Heroku Collaboration model](https://devcenter.heroku.com/categories/collaboration). Changes deployed from Dropbox are committed to the app's git repo. Heroku will also sync Git pushes to linked Dropbox folders.

Collaborators on an app can each link their Dropbox accounts with the app. Collaborators using Dropbox will each get their own app folder in their Dropbox accounts. Changes are automatically synced to all linked Dropbox folders and collaborators using Git can pull changes deployed using Dropbox.

> callout
> You cannot use the Dropbox collaboration model with app-folders linked to Heroku apps. Dropbox App folders cannot be shared.

### Force pushes

If a collaborator force-pushes to the Heroku Git repo (using `git push heroku master -f`), Heroku will unlink any associated Dropbox folders for collaborators on the app (and potentially also for the user that force pushed, if that user uses Dropbox Sync). Heroku does this because there's no general way to generate a reasonable diff to send to Dropbox for forced Git pushes.

## Unlinking Dropbox

You can unlink an app from Dropbox in the app's "Code" tab. When unlinking and app, the app's folder will still be available in your Dropbox account, but it will no longer be updated with app changes from Heroku. It's safe to delete the app folder from Dropbox if you no longer need it.

You can also unlink your Heroku and Dropbox accounts in their entirety in the [Heroku account applications tab](https://dashboard-next.heroku.com/account/applications).

## FAQ

### .gitignore and ignored files

When committing changes deployed from Dropbox to the Heroku app's Git repo, Heroku Dropbox Sync will respect any [`.gitignore`](http://git-scm.com/docs/gitignore) files found in the Dropbox folder. Any files or directories in the Dropbox folder that are matched by patterns in the .gitignore file will not be committed to the apps Heroku repo.

Also note that the Dropbox client and service will ignore certain files such as `desktop.ini`, `thumbs.db` and `.ds_store`. See the [Dropbox documentation](https://www.dropbox.com/en/help/145) for details.

### App renames

When you rename a Heroku app that is synced with any user's Dropbox, Heroku will update the name of any synced Dropbox folders to match the new name of the app.

Renaming a Dropbox folder that's associated with a Heroku app will cause Heroku to unlink that app from the Dropbox account of the user that renamed the folder.

### Conflicted files in Dropbox folder

If you try to deploy from Dropbox and the Dropbox folder has files created as the result of conflicts (i.e. "conflicted copy"), you will get an error. Resolve the conflicts in your Dropbox folder, then delete the conflicted copies and try deploying again.