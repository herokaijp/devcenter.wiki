Facebookの_Graph API_と_Open Graph protocol_のおかげで、今は"ソーシャルグラフ"からデータを読んだり書いたりすることが、以前と比べてとても簡単になりました。ここに、いくつかの可能性を示します : 
<!-- With Facebook's _Graph API_ and the creation of the _Open Graph protocol_, it is now easier then ever before to read and write data from and to the "social graph".  Here's a few of the possibilities: -->

* あなたのWebページを完璧にFacebookのようなページに帰る事ができます。そう、まるでFacebookの中にいるような感じです。
* あなたはユーザに対してFacebookの認証系でログインさせる事が出来、彼らのユーザ体験をFacebookのプロフィールから得た情報を使って高めることができます。
* 画像、歌、記事などのあなたのページのあらゆる物に_いいね_ボタンを追加することができ、そしてユーザに対して彼らのどの友達が「いいね」をしたのかを伝える事ができます。

<!-- 
* You could turn your webpage into a fully-featured Facebook-like page, just like if you were inside Facebook.
* You can give your users the ability to sign in with their Facebook credentials and customize their experience with parameters taken from their Facebook profiles.
* You could add a _Like_ button to every object in your page such as images, songs, articles, etc., and tell your users which friends of theirs have liked your content.
-->

この記事の中で私は、あなたにどうやって開発を始めればいいのかを、とてもシンプルで機能的なFacebookアプリを作成しHerokuにデプロイすることで示したいと思います。
<!-- In this article I'll show you how to get started by making a very simple, but functional Facebook app and deploying it to Heroku. -->

{.note}
[デモで使うSinatraのアプリケーション][repo]のサンプルコードはGitHubで利用可能です。
<!-- Sample code for the [demo Sinatra application][repo] is available on GitHub. -->

Facebook アプリケーションの構造
------------------------------------------------------------

大切な事を初めにやりましょう、Facebookのアプリケーションの裏側にある構造をいくつか把握をします。これは長い目で見て、あなたの時間の節約に多いになります。嘘ではありません。
<!-- First things first, you need to understand some of the underlying architecture of a Facebook app.  It'll save you a lot of time in the long run. I mean it. -->

Facebookアプリケーションには、実際は２つのアプリケーションがあります。: **コンテナアプリケーションとWebアプリケーションです。**
<!-- A Facebook application is actually two applications: **A container application and a web application.** -->

あなたがFacebookのサイトで、Facebookアプリケーションを作る時、あなたが実際に作っている物はあなたのWebアプリケーションのコンテナです。
<!-- When you create a Facebook application in the Facebook site what you are actually creating is the container of you web app. -->

* 一つは、__いいね__や__シェア__ボタンなど、www.yourcompany.com と言うような機能をあなたのサイトに足すために、Facebook APIを使うものがあります。これは[Facebook for Websites](http://developers.facebook.com/docs/guides/web)と呼ばれます。
* Facebook上で"動いている"アプリケーションもあります。これらはあなたのプロファイルに追加したアプリケーションで、Facebook.com内から使用します。これらは[Canvas Applications](http://developers.facebook.com/docs/guides/canvas/)と呼ばれます。
<!-- 
* Ones that use the Facebook APIs to add features such as _Like_ and _Share_ buttons to your own website at, say, www.yourcompany.com. This is called [Facebook for Websites](http://developers.facebook.com/docs/guides/web).
* Apps that "live" on Facebook. These are the apps you add to your profile and use from within Facebook.com. Those are called [Canvas Applications](http://developers.facebook.com/docs/guides/canvas/).
-->

この記事の中では、私は後者の種類、Canvas Applicationをどのように構築していくかを見せるのにだけ集中しようと思います。
<!-- In this article, I'm going to focus exclusively on showing you how to build the latter kind, the Canvas app. -->

Canvas Application は実際は２つの違う部分から出来上がっています: **Facebook.comで定義されるコンテナ、そしてあなたが定義した明示的なロジックや振る舞い、ビューなどを提供するコンテナと接続する外部のWebアプリケーションです。**
<!-- A Canvas app is actually made up of two different parts: **A container that's defined on Facebook.com, and an external web app that connects to the container, supplying the specific logic, behavior and views you define**. -->

このCanvasページを設定してあなたが始めにFacebookアプリケーションを作成した時、あなたが実際に作っているものはあなたのWebアプリケーションのコンテナです。Canvasの例えをもっとはっきりさせるために、外部のWebアプリケーションは絵だと考えてください。Facebook自身はスタンドで、コンテナはキャンパスになります。
<!-- When you initially create a Facebook application by setting up its Canvas Page, what you are actually creating is the container of your web app. To complete the Canvas analogy, think of the external web application as if it were a painting. Facebook itself would then be the stand and the container would be the canvas. -->

要点をまとめると、、あなたのFacebookのCanvas Applicationは以下の物からなります : 
<!-- In summary, you Facebook Canvas app will be made of: --> 

* Facebookに置かれているスタンドとキャンバス。
* あなたが今まで作ってきたものと何ら変わりのない、あなたのWebアプリケーション。これらはFacebookのサーバには置かれません、Herokuにこれを置きます。
<!--
* The stand and the canvas, hosted on Facebook.
* Your web application, which is not different than any other application you've made before, is not hosted on any Facebook server; you're going to host it on Heroku.
-->

あなたの顧客が知っている限りでは、単一のアプリケーションに見えるでしょう。これらの構成物を適切に一緒に動かすためには、以下の３つの行程を伴います : 
<!-- As far as your customers know, it will look like a single application.  To get these components to work together properly it involves a process of three phases: -->

* 制作
* 関連づけ
* 設定
<!-- 
* Creation
* Association
* Configuration
-->

実際、関連づけは設定の一部ではありますが、物事を分離して考えるためにこのプロセスで考えるのを私は好んでいます。
<!-- Actually, the association is part of the configuration, but I like to think of the process this way to keep things separate. -->

### **制作**

#### Facebook Canvas Application

これは一番始めの部分で、あなたはただFacebookのDeveloperサイトに行き、[新しいアプリケーションの設定](http://www.facebook.com/developers/createapp.php)をする必要があります。
<!-- This is the easiest part, you just have to go to the Facebook Developer site and [setup a new application](http://www.facebook.com/developers/createapp.php). -->

![Create Application](https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/152-original.jpg?1364310278 'Create Application')

{.note}
見ての通り、(ダイアログが日本語の場合)**Herokuが提供する無料ウェブホスティングを利用します。**というチェックボックスを選べると思いますが、チェックしないでください。今回はアプリケーションを手動でアップします。
<!-- As you can see, you can select **Yes, I would like free web hosting provided by Heroku**, but don't check it, we'll host the app manually. -->

"My Application"のように、あなたの好きなアプリケーション名前を_アプリ名_フィールドに入力し、そしてポリシーに同意した上で_続行_をクリック、_セキュリティチェック_を通過すると、あなたが新しく作ったアプリケーションの_基本設定_が表示されます。
<!-- Input whatever application name you want in the _App Name_ field, like "My Application", then agree the terms and click _Continue_, after passing the _Security Check_ you'll be presented with the _Basic Information_ of your brand new application. -->

![Basic Information!](https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/155-original.jpg?1364311355 'Basic Information!')

素晴らしい！これであなたの[Canvas Application](http://developers.facebook.com/docs/guides/canvas/)が出来上がったので、これから既存のWebアプリケーションをこれに関連づけすることにしましょう。
<!-- Cool, you've just created your [Canvas Application](http://developers.facebook.com/docs/guides/canvas/), now you'd need to associate it with an existing web app. -->
 
####Web application

とりあえず、Facebookに関連づけたいWebアプリケーションを既にあなたが持っている事にし、**_http://my.herokuapp.com/_**にホストしていると仮定しましょう。
<!-- For the moment, let's assume you already have a web application you'd like to associate with Facebook and let's assume you are hosting it in **_http://my.herokuapp.com/_** -->

### **関連づけ**

<div class="callout" markdown="1">前に開いていたウィンドウを閉じてしまった場合は、[Apps](https://developers.facebook.com/apps)ページからあなたの全てのアプリケーションにアクセスする事が出来ます。あなたが作ったアプリケーションをクリックして、**アプリを編集** ボタンをクリックしてください。</div>
<!-- div class="callout" markdown="1">In case you closed the previous window you can access all your applications in the [Apps](https://developers.facebook.com/apps) page. Click the application you just created and click the **Edit Settings** button.</div -->

**Facebookでログイン可能なウェブサイト**と**Facebook上のアプリ**という項目に注目してください。ここには既存のWebアプリケーションとあなたの[Canvas Application](http://developers.facebook.com/docs/guides/canvas/)を関連づけるのに必要な全ての設定があると思います。
<!-- I'd like you to pay attention to the **Website with Facebook Login** and **App on Facebook** sections, here you'll find all the settings you need to associate your existing web app with your [Canvas Application](http://developers.facebook.com/docs/guides/canvas/). -->

* **サイトURL** - あなたのウェブサイトのURLです。FacebookはこのURLにのみリダイレクトします（OAuthするのに重要です）
* **キャンパスページ**  - これはあなたのアプリケーションにとっての唯一のアクセスポイントです。例えば、http://apps.facebook.com/my\_facebook\_app/。
* **キャンパスURL** - FacebookはこのURLからコンテンツを引っ張ってきます。そしてiframe(これについては後でもっと扱います)に配置をします。例えば、 **_http://my.herokuapp.com/canvas/_** です。(最後にあるスラッシュは必須です).
<!-- 
* **Site URL** - URL for your website, Facebook will only redirect to this URL (important for OAuth)
* **Canvas Page**  - It's an unique access point for your application, for instance, http://apps.facebook.com/my\_facebook\_app/.
* **Canvas URL** - Facebook will pull content from this URL and put it in an iframe (more on that later), for instance, **_http://my.herokuapp.com/canvas/_** (the trailing slash is mandatory).
-->

これで、あなたのユーザが **_http://apps.facebook.com/my\_facebook\_app/_**を見た時に、以下のフローを辿るようになるでしょう : 
<!-- Now, when your users browse **_http://apps.facebook.com/my\_facebook\_app/_**, the flow would be: -->

* Facebookは[IFrame](http://www.w3schools.com/tags/tag_iframe.asp) (インラインフレーム) を含んだ私たちの[Canvas Application](http://developers.facebook.com/docs/guides/canvas/)(HTMLのページ)を見せます。
* このIFrameは**_http://my.herokuapp.com/canvas/_**を表示します。
<!--
* Facebook will show them our [Canvas Application](http://developers.facebook.com/docs/guides/canvas/) (an HTML page) which contains an [IFrame](http://www.w3schools.com/tags/tag_iframe.asp) (inline frame) 
* Such IFrame will in turn show **_http://my.herokuapp.com/canvas/_**
-->

こういった種類のアプリケーションは**IFrame Canvas Applications**と呼ばれます。
<!-- These kind of applications are called **IFrame Canvas Applications**. -->

![Application in Canvas](https://s3.amazonaws.com/heroku.images/facebook-article/architecture/application_in_canvas.gif)

{.note}
IFrame Canvas Applicationは実際にはFacebookのメッキ(ヘッダ）に包まれたIFrameです。このIFrameはあなたのアプリケーションの**キャンバスURL**か**セキュリティで保護されたキャンバスのURL**のどちらかを指します。
<!-- An IFrame Canvas Application is actually an IFrame surrounded by the Facebook chrome (header), this IFrame points to your application's **Canvas URL** or **Secure Canvas URL**. -->

なにか試してみましょう。
<!-- Let's try something. -->

恐れずに、**Canvas URL**を_http://www.heroku.com/_に変更し、ブラウザであなたの**キャンパスページ**(https://apps.facebook.com/your\_namespace)を開いてみましょう。何が見えましたか？そうです、Herokuのサイトですよね。これが、なぜあなたのWebアプリケーションが実際そうでないのに、Facebookの中にあるように見える理由です。 
<!-- Without any fear, change the **Canvas URL** to be _http://www.heroku.com/_, now open your **Canvas Page** (https://apps.facebook.com/your\_namespace) in your browser. What do you see? Yes, the Heroku site, this is why it looks like your web application is inside Facebook when it is not. -->

### **設定**

それでは、アプリケーションの説明やロゴ、アイコンなどをカスタマイズするために、全ての他の設定を編集してみましょう。これはとても単純な作業になるので、ここでは触れません。
<!-- Now it's time edit all the other settings to customize your application: description, logo, icon, etc. It's a very straight-forward phase, so I won't touch it here. -->

### **キャンパスアプリケーションとWebアプリケーション、そしてFacebookの間でのインタラクション**

Facebookは、あなたのアプリケーションがソーシャルグラフのデータ、もっとに言うとあなたのアプリケーションのユーザのデータを使ってインタラクションできるようにする二つの仕組みを持っています。
<!-- Facebook has two mechanisms to let your web applications interact with the data of its social graph, more precisely, with the data of the users of your applications: -->

* [Graph API](http://developers.facebook.com/docs/api) - パワフルだけどシンプルなRESTful APIです。
* [XFBML](https://developers.facebook.com/docs/reference/javascript/FB.XFBML.parse/) - eXtended Facebook Markup Language
<!--
* [Graph API](http://developers.facebook.com/docs/api) - A powerful yet simple RESTful API
* [XFBML](https://developers.facebook.com/docs/reference/javascript/FB.XFBML.parse/) - eXtended Facebook Markup Language
-->

あなたのアプリケーションがユーザから情報を取得したい場合、[Graph API](http://developers.facebook.com/docs/api) をいろいろな面で使う事になります。なのでこの記事では、[Graph API](http://developers.facebook.com/docs/api)に集中したいと思います。なぜなら、[XFBML](https://developers.facebook.com/docs/reference/javascript/FB.XFBML.parse/)でデータのやり取りをするよりもよりもイケでる方法だからです。
<!-- When your application wants to retrieve information from your users you'll use the [Graph API](http://developers.facebook.com/docs/api) in one way or other, so in this article I'm going to focus on [Graph API](http://developers.facebook.com/docs/api) since it's a more modern way to interact with the data than [XFBML](https://developers.facebook.com/docs/reference/javascript/FB.XFBML.parse/). -->

これはFacebookアプリケーションが[Graph API](http://developers.facebook.com/docs/api)を使ってどうやってやりとりをするかの図です。
<!-- Here's a diagram of how Facebook applications interact with the [Graph API](http://developers.facebook.com/docs/api) -->

1. ユーザがhttp://apps.facebook.com/my_facebook_appをリクエストします。
2. Facebookが、Facebookの枠とIFrameを含んだHTMLのコードを返します。
3. IFrameがCanvasURLを通してあなたのサーバへリクエストを投げます。
4. あなたのWebはGraphAPIへ、現在のユーザの名前を問い合わせます。
5. FacebookはJSONのデータを返却します
6. あなたのアプリケーションは、現在のユーザの名前を表示しているHTMLのレスポンスを組み立て、IFrameの中に表示します。

<!-- 
1. User requests http://apps.facebook.com/my_facebook_app
2. Facebook returns HTML code with the Facebook chrome and the IFrame
3. The IFrame requests the Canvas URL to your server
4. Your web asks for the current user's name to the Graph API
5. Facebook responds with the data in JSON format
6. Your app builds an HTML response to show the name of the current user and it is shown in the IFrame
-->

![Graph API interaction](https://s3.amazonaws.com/heroku.images/facebook-article/architecture/graph_api_interaction.gif)

もしあなたのアプリケーションがJavascript経由で[Graph API](http://developers.facebook.com/docs/api)へリクエストを投げる場合、このやり取りはFacebookサーバと直接行われます。ここに例を示します : 
<!-- If your application requests the [Graph API](http://developers.facebook.com/docs/api) via Javascript, the communication would be directly with the Facebook servers.  Here's an example: -->

ここに名前を取得するJavascriptのスニプレットががあります : 
<!-- Here's a code snippet in Javascript to retrieve the name: -->

    :::javascript
    <script>
      FB.api('/me', function(response) {
        alert(response["name"]);
      });
    </script>

FacebookはJSONでレスポンスを返却し、そしてこれはコールバック関数によってパースされ、現在のユーザの名前をアラートで表示します。
<!-- Facebook returns the response in JSON and its parsed by the callback function and it alerts with the name of the current user. -->

![Call Graph API with JS](https://s3.amazonaws.com/heroku.images/facebook-article/architecture/call_graph_api_with_js.gif)

Facebook Graph API
------------------------

[Graph API](http://developers.facebook.com/docs/api)はFacebookソーシャルグラフの中の物や繋がりを読んだり書いたりすることを可能にします。使い方はとても簡単で、すでになじみ深いであろう[RESTful](http://www.restapitutorial.com/)な構造にとても近い形になっています。
<!-- The [Graph API](http://developers.facebook.com/docs/api) enables you to read and write objects and connections in the Facebook social graph. It's quite easy to use, and sticks very closely to  [RESTful](http://www.restapitutorial.com/) architecture, which you might already be familiar with. -->

APIを理解するために、私たちはFacebook上の全ての物を_オブジェクト_として考える必要があります。写真、イベント、、コメント、友達、タグ、グループなどです。そして私たちは全てのFacebookのオブジェクトがユニークなIDを持っていることを知っている必要があります。
<!-- To understand the API, we have to think of every single thing in Facebook as _objects_: photos, events, comments, friends, tags, groups, etc. and we must know that every object in Facebook has an unique identifier, an ID. -->

では、ブラウザを使ってGraph APIにクエリを投げてみましょう。Miles Davisのページの情報を取得するために、以下のリンクをクリックしてみて下さい。
<!-- Ok, let's query the Graph API with our browser. Click the following link to see the information of the Miles Davis page. -->

[http://graph.facebook.com/57796847423](http://graph.facebook.com/57796847423)

今、[JSON](http://en.wikipedia.org/wiki/JSON)で書かれたレスポンスが見えたはずです。ほとんど以下のような見た目になっていたでしょう : 
<!-- Now you should be see the response in [JSON](http://en.wikipedia.org/wiki/JSON), most likely something that looks like this: -->

    :::javascript
    {
      "id": "57796847423",
      "name": "Miles Davis",
      "link": "http://www.facebook.com/MilesDavis",
      "category": "Musicians",
      "username": "MilesDavis",
      "genre": "Jazz",
      "bio": "...",
	  "likes": 1338242,
	  ...
    }

では_ユーザ名_をパラメータとしてAPIに渡しながらクエリを投げてみましょう : 
<!-- Now, we're going to query the API passing the _username_ as parameter: -->

[http://graph.facebook.com/MilesDavis](http://graph.facebook.com/MilesDavis)

同じレスポンスが得られるはずです。
<!-- We should get the same response. -->

Graph APIはページ上のあるパブリックな情報とプライベートな情報を明らかにします。[Graph API reference > Page](http://developers.facebook.com/docs/reference/api/page)画面を確認する事で、違う種類の情報を探すためのさらなるアクセスポイントについて学ぶことができます(**Connections**ヘッダの下を見てください)。
<!-- The Graph API exposes certain public and private information of the page.  By consulting the [Graph API reference > Page](http://developers.facebook.com/docs/reference/api/page) can learn about additional access points to find different types of information (look under the **Connections** header). -->

このコネクションの一部に_ポスト_と呼ばれる物があります。試してみましょう : 
<!-- Once of these connections is called _posts_, let's try it: -->

[http://graph.facebook.com/MilesDavis/posts](http://graph.facebook.com/MilesDavis)

以下のような物を見る事が出来ました : 
<!-- Right now I see something like this: -->

    :::javascript
    {
      "data": [
        {
          "id": "57796847423_126368887412272",
          "from": {
          "name": "Miles Davis",
          "category": "Musicians",
          "id": "57796847423"
        },
        "message": "Drummer Lenny White on Bitches Brew",
        ...
      ]
    }

これはMiles Davisさんの_ポスト_オブジェクトの配列です。[Graph API reference > Post](http://developers.facebook.com/docs/reference/api/post)画面では、_コメント_と呼ばれるコネクションも同様に存在し、以下のURLでアクセスできると書かれています : 
<!-- It's an array of Mils Davis' _Post_ objects, and the [Graph API reference > Post](http://developers.facebook.com/docs/reference/api/post) page says there's also connection called _Comments_ and that I can access with the following URL: -->

[http://graph.facebook.com/57796847423_126368887412272/comments/](http://graph.facebook.com/57796847423_126368887412272/comments/)

すばらしいですね、私たちは**57796847423_126368887412272**というIDを使ってこのポストのコメントを取得することができました。
<!-- Cool, we are fetching the comments of the post using its ID, which is **57796847423_126368887412272**. -->

これが、どうやってGraph APIが動くかの基本です。 更に学ぶには、[Graph API overview page](http://developers.facebook.com/docs/api)を確認してください。
<!-- This is basically how the Graph API works.  To learn more please go to the [Graph API overview page](http://developers.facebook.com/docs/api). -->

これまで、私たちはパブリックな情報にアクセスしてきました、しかし残念ながらもし私たちがプライベートな情報にアクセスしたいと思ったならば、この方法ではできません。Facebookはプライベートな情報へのアクセスを、私たちが明示的にユーザに認証させるアプリケーションを持っている場合にのみ、許可します。
<!-- So far we've been accessing public information, and unfortunately if we want to access private information we won't be able to do it this way.  Facebook only allows us to access private information if we have a Facebook application which is explicitly authorized by our users. -->

### **認証及び権限付与**

Facebookは認証と権限付与に[OAuth 2.0 プロトコル](http://wiki.oauth.net/OAuth-2)を使用しています。
<!-- Facebook uses the [OAuth 2.0 protocol](http://wiki.oauth.net/OAuth-2) for authentication and authorization. -->

[Facebook Authentication](http://developers.facebook.com/docs/authentication/)ページでは認証プロセスについての良い説明ががあります。しかし私もここでその過程についての概要を書こうと思います : 
<!-- The [Facebook Authentication](http://developers.facebook.com/docs/authentication/) page explains the authentication process very well, but I'll try to summarize the process here: -->

あなたがローカル環境で実行しているアプリケーションサーバを持っているとしましょう : 
<!-- Let's say you have an app server running in your local environment: -->

APP ID と APP Secret を取得するために、新しいアプリケーションを登録し、これらの設定をしてください: 
<!-- Register a new application to get an APP ID and APP Secret, use this settings: -->

* **Site URL** => http://localhost:3000
* **Canvas Page** => http://apps.facebook.com/your_namespace/
* **Canvas URL** => http://localhost:3000/:
* **Secure Canvas URL** => https://localhost:443/:

以下のURLをブラウザで開いてください : 
<!-- Browse the following URL: -->
	
	https://graph.facebook.com/oauth/authorize?
		client_id=APP_ID&
		redirect_uri=SITE_URL/callback

*/callback*というルートはかならず必要です。
<!-- The */callback* route must exists. -->

もしユーザがアプリケーションに権限付与をした場合、Facebookは以下のURLにリクエストを投げます: 
<!-- If the user authorizes your application, Facebook will request the following URL: -->

	http://localhost:3000/callback?code=CODE

以下のURLで、コードをOAuthのアクセストークンコードに差し替えます : 
<!-- Exchange the code for an oauth access token in the following URL: -->

    https://graph.facebook.com/oauth/access_token?
       client_id=APP_ID&
       redirect_uri=SITE_URL/callback&
       code=CODE

Facebookはパラメータとしてアクセストークンを使用し、コールバックURLにリクエストをなげます : 
<!-- Facebook will request the callback url with the access token as parameter: -->

	http://localhost:3000/callback?access_token=token

これをDBやクッキーなど好きな場所に保存します。これがユーザの代わりにリクエストを投げるようになります。
<!-- Store it in a DB, cookie or wherever you want, it must be used to make requests on behalf of the user. -->

![Authorization process](https://s3.amazonaws.com/heroku.images/facebook-article/architecture/auth_process.gif)

これであなたのアプリケーションは認証され、ユーザは権限付与をしてくれました。しかしあなたは、どの情報にアクセスするべきなのかを迷っているでしょう。
<!-- Now your application has been authenticated and the user has authorized it, but you might be wondering what information we have access to. -->

答えは、一般的な情報だけです。メールアドレスや名前などです。
<!-- The answer is: only the general information: email, name, etc. -->

これはなぜかというと、あなたがどの種類の許可をユーザにもとめるかを求めるかを明示していなかった場合に、Facebookがデフォルトの許可範囲として定めているからです。
<!-- This happens when you don't specify what kind of permissions you're asking for, so Facebook sets the default permissions. -->

ここにどうやってユーザに更なる許可を求めるかを示します : 
<!-- Here is how you ask the user for extended permissions: -->

    https://graph.facebook.com/oauth/authorize?
        client_id=APP_ID&
        redirect_uri=SITE_URL/callback&
        scope=user_photos,user_videos,publish_stream

一度アクセストークンを取得すると、あなたのアプリケーションはすべての写真、ビデオへのアクセスが可能になり、さらにユーザのウォールへの書き込みも可能になります。
<!-- Once we get the access token, you application will be able to access all the photos, videos and even write to the users's wall. -->

これが、どうやって認証と権限付与がFacebook上で行われているかです。
<!-- That's basically how authentication and authorization works in Facebook. -->

The Open Graph protocol
------------------------

これまで私たちはFacebookアプリケーションに付いて話をしてきました。しかし私たちがもし、Facebookのアプリケーションを作らずに全てのFacebookの機能をメリットを私たちのWebページに取り込みたいとしたら？これが[Open Graph Protocol](http://developers.facebook.com/docs/opengraph)が作られた理由です。
<!-- So far we've been talking about Facebook applications, but what if we want to take advantage of all the Facebook features in our own Web pages without actually creating a Facebook application? That's what the [Open Graph Protocol](http://developers.facebook.com/docs/opengraph) was created for. -->

ここに Open Graph Protocol のドキュメントからの抜粋があります : 
<!-- Here are some excerpts of the Open Graph Protocol documentation: -->

  Open Graph Protocol はあなたのWebページをソーシャルグラフと統合させることを可能にします。
<!-- The Open Graph protocol enables you to integrate your Web pages into the social graph. -->

  あなたのWebページをグラフオブジェクトに帰るためには、Open Graph protocol &lt;meta> タグをいいねボタンをあなたのWebページに追加する必要があります。
<!-- To turn your web pages into graph objects, you'll need to add Open Graph protocol &lt;meta> tags and the Like button to your webpages. -->

ここに利用な&lt;meta&gt;タグの一覧があります : 
<!--Here's a list of available &lt;meta&gt; tags: -->

* **og:title** - グラフの中に現れるオブジェクトのタイトルです。
* **og:type** - オブジェクトの種類です。
* **og:image** - グラフのなかでオブジェクトの顔になるイメージのURLです。
* **og:url** - オブジェクトの標準となるURLです。グラフの中で恒久的なIDとして使われます。
<!--
* **og:title** - The title of your object as it should appear within the graph.
* **og:type** - The type of your object.
* **og:image** - An image URL which should represent your object within the graph.
* **og:url** - The canonical URL of your object that will be used as its permanent ID in the graph
-->

加えて、Facebookは、Facebookで私たちのページに接続するのに必要な２つのフィールドを加えるために、基本的なメタデータを拡張しました : 
<!-- In addition, Facebook have extended the basic meta data to add two required fields to let us connect our pages with Facebook: -->

* **og:site_name** - 人が読める、あなたのサイトの名前です。
* **fb:admins** or **fb:app\_id** - このページの管理者となるアプリケーションIDかFacebookユーザのIDの、コンマで区切られたリストです。
* **og:description** - あなたのページに関する、１〜２文の文章です。
<!--
* **og:site_name** - A human-readable name for your site.
* **fb:admins** or **fb:app\_id** - A comma-separated list of either Facebook user IDs or a Facebook Platform application ID that administers this page.
* **og:description** - A one to two sentence description of your page.
-->

これはあくまでも簡単なタグリストで、[他の物](https://developers.facebook.com/docs/opengraph/property-types/)、例えば、場所や連絡先の情報なども定義できるものがあります。
<!-- This is a short list of tags, there are [another ones](https://developers.facebook.com/docs/opengraph/property-types/) you can use to define the location of a place or contact information, etc. -->

ご覧の通り、これはすべて[いいねボタン](http://developers.facebook.com/docs/reference/plugins/like)に関するものであり、ユーザが[いいねボタン](http://developers.facebook.com/docs/reference/plugins/like)を使って私たちのURLを「いいね」してくれたときのストリーム更新の公開についてです。では、ページを作って、ページをグラフオブジェクトに変えてみましょう :
<!-- As you can see, this is all about the [Like button](http://developers.facebook.com/docs/reference/plugins/like) and publishing stream updates when users likes our URL using the [Like button](http://developers.facebook.com/docs/reference/plugins/like), so let's create a page and turn it into a graph object: -->

これが私たちのページの基本的なものです : 
<!-- This would be our basic page: -->

    :::html
    <html>

      <head>
        <title>Heroku Docs & FAQs</title>
      </head>

      <body>
        <b>Heroku Docs & FAQs</b>
      </body>

    </html>

そしてこれが私たちのページをグラフオブジェクトに変えたものです。:
<!-- And this would be our page turned into a graph object: -->

    :::html
    <html>

      <head>
        <title>Heroku Docs & FAQs</title>
        <meta property="og:title" content="Heroku Docs and FAQs"/>
        <meta property="og:type" content="blog"/>
        <meta property="og:image" content="http://ander.heroku.com/images/ruby.png"/>
        <meta property="og:url" content="http://docs.heroku.com/"/>
        <meta property="og:site_name" content="Heroku"/>
        <meta property="fb:admins" content="YOUR_FACEBOOK_ID_HERE"/>
      </head>

      <body>
        <b>Heroku Docs & FAQs</b>
        <br />
        <iframe src="http://www.facebook.com/plugins/like.php?href=http%3A%2F%2Fdocs.heroku.com%2F&amp;layout=standard&amp;show_faces=true&amp;width=450&amp;action=like&amp;colorscheme=light&amp;height=80" scrolling="no" frameborder="0" style="border:none; overflow:hidden; width:450px; height:80px;" allowTransparency="true"></iframe>
      </body>

    </html>

これで、私たちが実際にFacebookアプリケーションを作り始める上で必要なことを全て知る事が出来ました。それでは一番大切な部分部分である、どうやってRubyでこれを作り（そしてHerokuにデプロイする）のかについて、学び始めましょう。
<!-- Now we know all we need to start creating real Facebook applications begin learning the most important part, how to make them in Ruby (and deploy them on Heroku). -->

シンプルなFacebookアプリケーションの作成
------------------------------------------

楽しい部分は最後に訪れます、私たちはまさにシンプルなFacebookアプリケーションを作ろうとしているのです！どうシンプルかって？このアプリは、面白い記事のリンクのシンプルなリスト、ログインボタン、そしていくつかのいいねボタンがあります。（いいねぼたんはユーザがログインした時だけ表示されます）。
<!-- The fun part has finally arrived, we're about to make a simple Facebook application! How simple?  It will show a simple list of links to interesting articles, a Login button, and some Like buttons (We'll show the Like buttons only if the user has logged in via Facebook). -->

これはこのアプリケーションが持つ機能の一覧です :
<!-- Here's a list of feature this application will have: -->

1. 単体のアプリケーションとして使う事が出来ます。(Facebook外で)
2. Canvasアプリケーションとして使う事ができます。(Facebook内で)
3. 単体のアプリケーションとして使っているときはログインボタンを表示します。(Facebook認証でログインするためです)
4. Canvasアプリケーションとして使う場合は自動ログインをします。
5. リンクのショートリストを表示します。そして一度ユーザがログインしたならば、ユーザはこれらのリンクとアプリケーション自体を「いいね」することができます。
6. ログアウトボタンが表示されます。
<!-- 
1. It will be ready to be used as standalone application (outside Facebook).
2. It will be ready to be used as a Canvas Application (inside Facebook)
3. When used as a standalone application it will show a Login button (to login with Facebook credentials).
4. When used as a Canvas Application it will login automatically.
5. It will show a short list of links, and once the user is logged in, the user will be able to like the links and the application itself.
7. It will show a Logout button.
-->

とてもシンプルですね
<!-- Very simple. -->

あなたがRuby1.9系を使用して、すでに[Heroku Toolbelt](https://toolbelt.heroku.com/)をインストールしている事を前提としようと思います。
<!-- I'll assume you're using Ruby 1.9.x, and that you've installed the [Heroku Toolbelt](https://toolbelt.heroku.com/).  -->

もし別のバージョンのRubyを使っている場合は、[RVMを使ってRuby1.9系をインストール](http://amerine.net/2010/02/24/rvm-rails3-ruby-1-9-2-setup.html)することをおすすめします。もし[RVM](http://rvm.beginrescueend.com/) (Ruby Version Manager)を使うなら、以下のコマンドに_sudo_(Unix系のOsだけですが)をつけて実行するする必要はないでしょう。
<!-- If you are using any other version of Ruby I'd suggest you to [install Ruby 1.9.x with RVM](http://amerine.net/2010/02/24/rvm-rails3-ruby-1-9-2-setup.html). If you're going to use [RVM](http://rvm.beginrescueend.com/) (Ruby Version Manager) you won't need to prefix the following commands with _sudo_ (Unix-like OSs only). -->

### 必要なGemのインストール

bundlerを持っているかどうかを確認します : 
<!-- We'll need to make sure we have bundler: -->

    :::term
    $ sudo gem install bundler

まだHerokuのアカウントを登録していないのならば、いい機会なので[ここをクリックしてアカウントを登録しましょう](https://id.heroku.com/signup)。
<!-- If you haven't signed up for Heroku yet, now would be a good time. [Click here to sign up](https://id.heroku.com/signup). -->

#### ほかにどんなGemを使うの？

* [Sinatra](http://www.sinatrarb.com/)。これはRubyですばやくWebアプリケーションが作れる[DSL](http://en.wikipedia.org/wiki/Domain-specific_language)です。
* [omniauth-facebook](https://github.com/mkdynamic/omniauth-facebook).

#### Bundlerを使ってのGemのインストール

<div class="callout" markdown="1">
Bundlerを使う事のメリットについて知りたい場合は、[この Yehuda Katz さんのポストがいい参考になります](http://yehudakatz.com/2010/04/12/some-of-the-problems-bundler-solves/)。
</div>
<!--div class="callout" markdown="1">
If you want to know the advantages of using Bundler please [check this Yehuda Katz' post out](http://yehudakatz.com/2010/04/12/some-of-the-problems-bundler-solves/)
</div-->

作業工程はきわめて単純です :
<!-- Its workflow is very simple: -->

    :::term
    $ bundle init
    Writing new Gemfile to ~/simplest_fb_app/Gemfile

_気をつけてください、BundlerというGemはコマンドライン上で使っている間は**bundle**と表記します_
<!-- _Take into account that the gem is called Bundler while the command-line utility is called **bundle**_ -->

お好みのテキストエディタでGemfileを以下のように編集してみてください : 
<!-- Edit the Gemfile with your preferred text editor to let it look like this: -->

    :::ruby
	source "https://rubygems.org/"

	gem 'sinatra'
	gem 'sinatra-contrib'
	gem 'omniauth-facebook', '1.4.0'

ではGemをインストールしてみましょう : 
<!-- Let's install our dependencies: -->

    :::term
    $ bundle install

### **準備完了！さあ始めよう！**

始めのステップはFacebook上で[Canvas Applicationを作る事](http://www.facebook.com/developers/createapp.php)でしょう。私は **Faceboku2** と名付けますが、好きな名前を付けてもらって構いません。
<!-- The first step will be to [create a Canvas application](http://www.facebook.com/developers/createapp.php) in Facebook, I'll name it **Faceboku2** but you can name it whatever you want to. -->

私たちのアプリケーションの設定はこのような感じになるでしょう : 
<!-- These would be our application settings: -->

**Site URL** = http://faceboku2.herokuapp.com

**Canvas Page** => http://apps.facebook.com/faceboku (you use a different one)

**Canvas URL**  => http://faceboku2.herokuapp.com/canvas/

**Secure Canvas URL** => https://faceboku2.herokuapp.com:443/canvas/

ローカルでテストするためにはこうします : 
<!-- for local testing it'd be: -->

**Site URL** = http://localhost:9292

**Canvas URL**  => http://localhost:9292/canvas/

**Secure Canvas URL** => https://localhost:443/canvas/

**http://localhost:9292** を使うのは、これだとHerokuにデプロイする前にFacebookアプリケーションをテストすることができるからです。
<!-- We're using **http://localhost:9292** because that way we'll be able to test our Facebook application before we deploy it to Heroku. -->

次は、Sinatraのアプリケーションです。
<!-- What's next? our Sinatra application. -->

あなたのシステム上の好きな場所に、_**simplest\_fb\_app**_というディレクトリを作成してください。私はホームディレクトリに作りました : 
<!-- Create a directory called _**simplest\_fb\_app**_ wherever you want in your system, I'll do it in my home directory: -->

    :::term
    $ mkdir ~/simplest_fb_app

そうしたら、以下のファイル達とディレクトリを作成します : 
<!-- then create the following files and directories on it: -->

* **faceboku.rb** (おそらくキャンパスアプリケーションを名付けたあとにこのファイルを名付ける事になるでしょう)
* **config.ru** (Rackベースのアプリケーション向けのrackupファイルです)
* **views/** (ビューのためのフォルダです)
* **views/layout.erb**
* **views/index.erb**

私はこれを以下のようにしました : 
<!-- I'll let these files look like this: -->

**faceboku.rb**

    :::ruby
	require 'sinatra'
	require "sinatra/cookies"
	require 'omniauth-facebook'
	require './helpers/get_post'

	enable :sessions

	set :protection, :except => :frame_options

	configure do
	  set :redirect_uri, nil
	end

	OmniAuth.config.on_failure = lambda do |env|
	  [302, {'Location' => '/auth/failure', 'Content-Type' => 'text/html'}, []]
	end

	APP_ID = "YOUR APP ID"
	APP_SECRET = "YOUR APP SECRET"

	use OmniAuth::Builder do
	  provider :facebook, APP_ID, APP_SECRET, { :scope => 'email, status_update, publish_stream' }
	end

	get_post '/' do
	  @articles = []
	  @articles << {:title => 'Getting Started with Heroku', :url => 'https://devcenter.heroku.com/articles/quickstart'}
	  @articles << {:title => 'Deploying Rack-based apps in Heroku', :url => 'http://docs.heroku.com/rack'}
	  @articles << {:title => 'Learn Ruby in twenty minutes', :url => 'http://www.ruby-lang.org/en/documentation/quickstart/'}

	  erb :index
	end

	get '/auth/facebook/callback' do
	  fb_auth = request.env['omniauth.auth']
	  session['fb_auth'] = fb_auth
	  session['fb_token'] = cookies[:fb_token] = fb_auth['credentials']['token']
	  session['fb_error'] = nil
	  redirect '/'
	end

	get '/auth/failure' do
	  clear_session
	  session['fb_error'] = 'In order to use all the Facebook features in this site you must allow us access to your Facebook data...<br />'
	  redirect '/'
	end

	get '/login' do
	  if settings.redirect_uri
	    # we're in FB
	    erb :dialog_oauth
	  else
	    # we aren't in FB (standalone app)
	    redirect '/auth/facebook'
	  end
	end

	get '/logout' do
	  clear_session
	  redirect '/'
	end

	post '/canvas/' do

	  redirect '/auth/failure' if request.params['error'] == 'access_denied'

	  settings.redirect_uri = 'https://apps.facebook.com/faceboku/'

	  url = request.params['code'] ? "/auth/facebook?signed_request=#{request.params['signed_request']}&state=canvas" : '/login'
	  redirect url
	end

	def clear_session
	  session['fb_auth'] = nil
	  session['fb_token'] = nil
	  session['fb_error'] = nil
	  cookies[:fb_token] = nil
	end

	__END__

	@@ dialog_oauth
	<script>
	  var oauth_url = 'https://www.facebook.com/dialog/oauth/';
	  oauth_url += '?client_id=153304591365687';
	  oauth_url += '&redirect_uri=' + encodeURIComponent('<%=settings.redirect_uri%>');
	  oauth_url += '&scope=email, status_update, publish_stream'

	  window.top.location = oauth_url;
	</script>

**config.ru** はこんな感じ : 
<!-- **config.ru** like this: -->

    :::ruby
	require './faceboku'

	run Sinatra::Application

**views/layout.erb**

    :::html
	<!DOCTYPE HTML>
	<html>
		<head>
			<meta property="og:title" content="List of Articles"/>
		    <meta property="og:type" content="website"/>
		    <meta property="og:image" content="http://faceboku.heroku.com/images/heroku_logo.png"/>
		    <meta property="og:url" content="http://faceboku.heroku.com/"/>
		    <meta property="og:site_name" content="Heroku:Interesting Articles"/>
		    <meta property="fb:admins" content="643897273"/>

			<title>Faceboku</title>
			<style>
				body { font-family: Arial; font-size: 20px ;}
				a { text-decoration: none; color: #333; }
				.logout a { color: #2554C7; font-size: 15px; }
				.article { font-size: 1.2em; }
				.like_site { font-size: 0.8em }
			</style>
		</head>
		<body>
			<%= yield %>
		</body>
	</html>

**views/index.erb**

    :::html
	<%=session['fb_error']%><br />

	<% if session['fb_auth'] %>
		<a href='logout'><img src='images/fb_logout_button.png'></a>
	<% else %>
		<a href='login'><img src='images/fb_login_button.png'></a>
	<% end %>

	<h3><%= 'Hello, ' + session['fb_auth']['info']['first_name'] + ', ' if session['fb_token'] %>Welcome to my list of interesting articles.</h3>

	<table>
		<% @articles.each do |article| %>
		<tr>
			<td class='article'>- <a href='<%=article[:url]%>' target='_blank'><%=article[:title]%></a></td>
			<td>
				<% if session['fb_auth'] %>
					<iframe src="http://www.facebook.com/plugins/like.php?href=<%=article[:url]%>&amp;layout=button_count&amp;show_faces=true&amp;width=450&amp;action=like&amp;colorscheme=light&amp;height=21" scrolling="no" frameborder="0" style="border:none; overflow:hidden; width:450px; height:21px;" allowTransparency="true"></iframe>
				<% end %>
			</td>
		</tr>
		<% end %>
	</table>

	<% if session['fb_auth'] %>
		<hr />
		<p><span class='like_site'>Do you like this site?</span></p>
		<p><iframe src="http://www.facebook.com/plugins/like.php?href=http%3A%2F%2Ffaceboku.heroku.com%2F&amp;layout=standard&amp;show_faces=true&amp;width=450&amp;action=like&amp;colorscheme=light&amp;height=80" scrolling="no" frameborder="0" style="border:none; overflow:hidden; width:450px; height:80px;" allowTransparency="true"></iframe></p>
	<% end %>

おぉ、なんて素晴らしいアプリケーションなんでしょう！実行してブラウザで見てみましょう！
<!-- Wow, what an amazing application!, let's run it and browse it! -->

**rackup**は、**Rack** Gem(**Sinatra**は**Rack**に依存関係があります)にインストールされているコマンドで、**rackup**は、もう既に用意している**config.ru**というファイルを見に行きます。早速実行してみましょう : 
<!-- **rackup** is a command-line utility installed with the **Rack** gem (**Sinatra** depends on **Rack**), **rackup** looks for a file called **config.ru**, which you already have, let's fire it: -->

    :::term
    $ rackup

ブラウザを開いて、[http://localhost:9292](http://localhost:9292)を見てみましょう。
<!-- Open your browser and point it to [http://localhost:9292](http://localhost:9292). -->

![Sinatra application!](https://s3.amazonaws.com/heroku.images/facebook-article/sinatra.gif)

これは簡単なアプリケーションです。これは私が先ほど言ったように、あなたのユーザに彼らのFacebookの認証情報でログインすることを許し、リンクとアプリ自体にに「いいね」してもらうことを許可します。
<!-- This is an easy application, it let your users to login with their Facebook credentials, it let them like your links and the application itself, as I mentioned earlier. -->

これはFacebookアプリケーションです、つまりは私たちはFacebookのサイトを見ながら確認することができます。試してみましょう。このURLを見てみてください。[http://apps.facebook.com/faceboku](http://apps.facebook.com/faceboku).
<!-- This is a Facebook application, which means we can see it in action in the Facebook site, let's try it, browse the following URL [http://apps.facebook.com/faceboku](http://apps.facebook.com/faceboku). -->

![Sinatra application inside Facebook!](https://s3.amazonaws.com/heroku.images/facebook-article/sinatra_on_facebook.gif)

存在してましたね！
<!-- And there it is! -->

Ok, しかしあなたはいつもローカルのマシンからアプリケーションを開く事はできないので、かならずアップされ実行されるようにする必要があります。Herokuほどシンプルな物はありません。４ステップで終わりますので、やってみましょう : 
<!-- Ok, but you can't serve your application from your local machine all the time, you need a server must always be up and running, nothing simpler than Heroku, it'll be a 4 steps process, let's do it: -->

アプリケーションディレクトリ内にいるとして、アプリケーションをGitのリポジトリにする必要があります : 
<!-- Assuming you are in your application directory you'll need to turn it into a git one: -->

    :::term
    $ git init

全てのファイルとディレクトリを追加します : 
<!-- Add all the files and directories to source control: -->

    :::term
    $ git add .

これらをローカルのリポジトリにコミットします :
<!-- Commit them to your local repository: -->

    :::term
    $ git commit -m "First version of my facebook application"

Herokuのアプリケーションを作成します : 
<!-- Create the Heroku application: -->

    :::term
    $ heroku create THE_NAME_YOU_WANT

これでアプリケーションが作られ、http://THE\_NAME\_YOU\_WANT.herokuapp.com.というURLに関連づけられました。Herokuにデプロイする時が来ました : 
<!-- Now your app has been created, and assigned the URL http://THE\_NAME\_YOU\_WANT.herokuapp.com. Time to deploy to Heroku: -->

    :::term
    $ git push heroku master

完了です！ 私たちのアプリケーションはHerokuにデプロイされました。今すぐ見たくないですか？ 簡単です : 
<!-- Done! Our application has been deployed to Heroku, wouldn't you like to see it right away? simple: -->

    :::term
    $ heroku open

素晴らしいですね、まさにここにあります。でも待って、もしあなたのキャンパスアプリケーションがまだローカルマシンを指しているようであれば、Herokuを指すようにしてください。変更して、[http://apps.facebook.com/your_namespace](http://apps.facebook.com/your_namespace)で確認すれば、大丈夫です！
<!-- Cool, it's right there, but wait, if your Canvas application is still pointing to your local machine, you now want it to point to Heroku, change it, browse to [http://apps.facebook.com/your_namespace](http://apps.facebook.com/your_namespace) and that'd be it! -->

また、このアプリケーションの[コードを落とすこと][repo]ができます。いくつかのコードに関する細かいマナーなどについて説明しているコメントを見る事が出来ます。
<!-- You can also [download the code][repo] of this application, you'll find some comments explaining the code in a detailed manner. -->

[repo]: https://github.com/rafmagana/Faceboku/tree/v2.0.0

最後に
-------------

見てきた通り、RubyでFacebookアプリケーションを作る事はシンプルで、Herokuにアップすることは更に簡単です。しかしながら、もしあなたが大きなアプリケーションを構築しようとしているのならば、Sinatra以外のより堅牢なWebフレームワークを検討した方がいいでしょう。ここでの一番わかりやすい選択肢は[Rails 3](http://rubyonrails.org/)です。
<!-- As you can see, building facebook applications with Ruby is simple and hosting with Heroku makes it even easier. However, if you're building a large application you may want to consult a more robust Web framework, other then Sinatra.  The most obvious choice here would be [Rails 3](http://rubyonrails.org/). -->

### Rails 3 と Facebook の統合

私は、既存のGemとRailsプラグインのほとんどが、新しい[Graph API](http://developers.facebook.com/blog/post/377)の代わりに、未だに[Facebook Connect](http://en.wikipedia.org/wiki/Facebook_Platform#Facebook_Connect)と[Old REST API](http://developers.facebook.com/docs/reference/rest/)を使っているのを見つけました。そしてその中のいくつかは、Ruby1.9とRails3の環境で動きません。
<!-- I've found that most of the existing gems and Rails plugins are still using [Facebook Connect](http://en.wikipedia.org/wiki/Facebook_Platform#Facebook_Connect) and the [Old REST API](http://developers.facebook.com/docs/reference/rest/) instead of the new [Graph API](http://developers.facebook.com/blog/post/377) and some of them don't even work with Ruby 1.9 and/or Rails 3. -->

以下の物はRuby1.9系+Rails3系で動く事を確認しています。
<!-- The following are proven to work with Ruby 1.9.x and Rails 3.0.0. -->

* **Gems**
  - [Cardinal Blue's rest-graph](http://github.com/cardinalblue/rest-graph)
  - [miniFB](http://github.com/appoxy/mini_fb)
  - [FBGraph](http://github.com/nsanta/fbgraph)
  - [Koala](http://github.com/arsduo/koala)
  - [Mogli](http://github.com/mmangino/mogli)
  - [fb_graph](https://github.com/nov/fb_graph)

* **Plugins**
  - [Facebooker2](http://github.com/mmangino/facebooker2)

* **Middlewares**
  - [OmniAuth](http://github.com/intridea/omniauth)
  - [omniauth-facebook](https://github.com/mkdynamic/omniauth-facebook)

## 便利なリソース

ここに少しだけ、HerokuへのホストとFacebookとの統合を始めるにあたり役立つかもしれないリソースを載せておきました。
<!-- Here are a few other resources you may find useful to get started integrating with Facebook, and hosting on Heroku. -->

#### Facebook
- [Facebook for Websites](http://developers.facebook.com/docs/guides/web)
- [Apps on Facebook](http://developers.facebook.com/docs/guides/canvas/)
- [Documentation](http://developers.facebook.com/docs/)
- [Developer Roadmap](http://developers.facebook.com/roadmap)
- [Developer Blog](http://developers.facebook.com/blog/)
- [Test Console](http://developers.facebook.com/tools/console/) - XFBMLとGraphAPIを試すためのコンソール
- [URL Linter](http://developers.facebook.com/tools/lint/) - Open Graph のパーサー

####Sinatra
- [Sinatra Book](http://sinatra-book.gittr.com/)

####Rails 3
- [Railscasts](http://railscasts.com/tags/27)
- [Dive into Rails 3](http://rubyonrails.org/screencasts/rails3)
- [Rails Tutorial](http://railstutorial.org/)

####Heroku
- [What is Heroku?](http://www.heroku.com/how/)
- [Quickstart guide](https://devcenter.heroku.com/articles/quickstart)