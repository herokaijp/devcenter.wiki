[Herokuダッシュボード](https://dashboard.heroku.com)を経由して、いつでもHerokuアカウント間でアプリケーションを移す事ができます。
課金に対する責任は、移行を承認したタイミングで新しいオーナーに移行され、元々のオーナーはこの時点までの使用に対する分の責任を追います。
以降が完了したあと、オリジナルのオーナーはアプリケーションのコラボレータになります。

<!--You can transfer applications between Heroku accounts at any time via the [Heroku Dashboard](https://dashboard.heroku.com). 
Billing responsibility will transfer to the new owner as of the time of accepting the transfer and the original owner will be responsible for pro-rated usage up until that point. 
After the transfer is complete, the original owner will now be a collaborator on the app.-->

## 移行の開始

現在のアプリケーションのオーナーは移行要求を開始する必要があります。移行を開始するために、オーナーはダッシュボードの中のアプリケーションページに移動します。以下のような見た目になります : 

![transfer](https://dl.dropbox.com/u/674401/devcenter/owner-transfer.png)

現在のオーナーであるならば、アプリケーションを移行するコラボレータを選択する事で、移行要求を開始することができます。

## 移行の承認

新しいオーナーは、ダッシュボードの上にある、一度発信された保留中の移行要求を承認する事で、移行を受けることができます : 

![acceptance](https://dl.dropbox.com/u/674401/devcenter/transfer-invite.png)

新しいオーナーは、全ての要求に対して、承認するか却下するかの選択肢を持っています。もし、有料のアドオンやDynoなど、アプリケーションに対してかかるコストがある場合、まだ支払い情報の入力が出来ていなければ、承認の前に入力を求められます。

## 移行の取り消し

オーナーは、新しいオーナーが移行要求を承認、もしくは却下する前に、移行要求を取り消すことができます。