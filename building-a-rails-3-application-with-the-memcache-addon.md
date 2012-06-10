webアプリケーションへキャッシュを追加することにより、劇的にパフォーマンスを改善することが出来ます。
複雑なDBへの問い合わせ結果や、高度な計算処理、外部リソースへの時間の要するコール、これらの結果は、
高速にO(1)のルックアップでアクセス可能となるシンプルなキー値へアーカイブすることが出来ます。

<div class="callout" markdown="1">
Rails 3.1でStatic asset caching　＋　Rack::Cacheを使う場合の概要は、<a href="/herokaijp/devcenter/wiki/rack-cache-memcached-static-assets-rails31">[こちらの記事]</a>にあります。
</div>

このチュートリアルでは、シンプルなRails 3.2アプリケーションをクリエートし、Herokuへディプロイ、そして高度なクエリーの結果をキャッシュするために[Memcache Add-on](/herokaijp/devcenter/wiki/memcache)を使用することで学んで行きます。

<p class="note" markdown="1">
勉強用のシンプルなコードは、GitHubに上がっています。[demo Rails application](https://github.com/mattmanning/memcache-example)
</p>

## アプリケーションのクリエート

スケルトンの作成のため、`rails`コマンドを使います:

    :::term
    $ rails new memcache-example
    $ cd memcache-example/

[Gemfile](http://devcenter.heroku.com/articles/bundler)内の下記個所を変更して下さい:

    :::ruby
    gem 'sqlite3'

を

    :::ruby
    group :development do
      gem 'sqlite3'
    end
    
    group :production do
      gem 'pg'
    end

へ変更して下さい。

こうすることで、本番環境のアプリが、Postgresのデータベースを使用することを保証します。

次に以下のコマンドを実行して下さい。:

    :::term
    $ bundle install --without production

このコマンドは、明記されたgemsのみをインストールするために使います。そして`Gemfile.lock`というファイルが作成されます。
`--without production`オプションは、pgのgemがローカルにインストールされることを防ぎます。

このプロジェクトをGitのリポジトリに作成し、変更をコミットして下さい。:

    :::term
    $ git init
    $ git add .
    $ git commit -m "first commit"

## Herokuへのディプロイ

Use the `heroku` command to provision a new Heroku app:
Heroku側に新しいアプリ作成するために、`heroku`コマンドを使用して下さい:

    :::term
    $ heroku create --stack cedar

その後で、Herokuへディプロイして下さい。:

    :::term
    $ git push heroku master

## Memcacheアドオンをインストールし、キャッシュを設定して下さい。

[Memcache](http://devcenter.heroku.com/articles/memcache#deploying_to_heroku)この記事にある通り、
Memcacheアドオン以外に、`dalli`というgemもインストールが必要です。:

ターミナルで以下を実行します。:

	:::term
	$ heroku addons:add memcache:5mb

`dalli`（memcacheクライアントのライブラリ）をインクルードするために、Gemfileを変更して下さい。:

	:::ruby
	gem 'dalli'

`dalli`により提供されるキャッシュの保管を利用するために、デフォルトで使用されるRailsのキャッシュを設定して下さい。
`config/environments/production.rb`にあるファイルに、下記を含めます。

	:::ruby
	config.cache_store = :dalli_store
	
このサンプルアプリがどのように動作するかを簡単に検証するために、元々備わっているキャッシュの機能を一時的にオフに
して下さい。下記の箇所をコメント化します。:

    :::ruby
    # config.action_controller.perform_caching = true

## 機能の追加

名前とemailアドレスだけのシンプルなテーブルへ、データの格納と参照を行うために、
Railsのscaffold generatorを使用して下さい。:

    :::term
    $ rails g scaffold contact name:string email:string
    $ rake db:migrate

rootのルートへ`contacts#index`をセットするために、`config/routes.rb`を下記のように編集して下さい。

    :::ruby
    root :to => 'contacts#index'

それから、`public/index.html`を削除して下さい。

変更をコミットし、Herokuへプッシュして下さい。下記のコマンドを使用し、リモートのデータベースをマイグレートして下さい。:

    :::term
    $ heroku run rake db:migrate

contactsのリストを確認するため、`heroku open`コマンドを使用すれば、Heroku上に作成したアプリを確認することが出来るでしょう。
"New Contact"のリンクを押し、いくつかのレコードを作成して下さい。

## キャッシュの追加

現在の`ContactsController`内のコードは、このような感じかと思います。:

    :::ruby
    def index
        @contacts = Contact.all
    
        respond_to do |format|
          format.html # index.html.erb
          format.json { render json: @contacts }
        end
    end

`/contacts`がリクエストされる度に、`index`メソッドが実行され、contactsテーブル内の全てのレコードをフェッチする
クエリーが走ります。
    
テーブルが小規模で、リクエストされる量も少ない場合、あまり問題にはなりませんが、
データ量が増え、ユーザー数も増えた場合、アプリのパーフォーマンスへ与えるインパクトは大きくなります。
`Contact.all`の結果をキャッシュしてみましょう。こうすることで、同一のページを訪問する度に、データベースへの
問い合わせが走ることはありません。

<div class="callout" markdown="1">
`Rails.cache.fetch`メソッドは、キー値の引数とブロックを設定することが出来ます。もしキー値が存在すれば、
対応する値が返されます。もしキー値が存在しなければ、ブロックが実行され、与えられたキー値に値が格納され、返されます。
</div>

`app/models/contact.rb`に下記のメソッドを追加して下さい。:

    :::ruby
    def self.all_cached
      Rails.cache.fetch('Contact.all') { all }
    end

`app/controllers/contacts_controller.rb`内の

    :::ruby
    @contacts = Contact.all

を下記に変更して下さい。

    :::ruby
    @contacts = Contact.all_cached

さらに、indexのページに統計情報を表示させてみましょう。`app/controllers/contacts_controller.rb`内の
`index`メソッドへ、下記の行を追加して下さい。:

    :::ruby
    @stats = Rails.cache.stats.first.last

それから、`app/views/contacts/index.html.erb`内の一番最終行に、下記のマークアップを追加して下さい。:

    :::html
    <h1>Cache Stats</h1>
   
    <table>
      <tr>
        <th>Metric</th>
        <th>Value</th>
      </tr>
      <tr>
        <td>Cache hits:</td>
        <td><%= @stats['get_hits'] %></td>
      </tr>
      <tr>
        <td>Cache misses:</td>
        <td><%= @stats['get_misses'] %></td>
      </tr>
      <tr>
        <td>Cache flushes:</td>
        <td><%= @stats['cmd_flush'] %></td>
      </tr>
    </table>

修正をコミットし、Herokuへプッシュして下さい。`/contacts`のページをリフレッシュすると、"Cache misses: 1"と
表示されるでしょう。これは、'Contact.all'キー値でフェッチしようと試みたものの、値が存在しなかったことを意味しています。
再度、ページのリフレッシュを行って下さい。そうすると、"Cache hits: 1"と表示されるでしょう。
今回は、先ほどのリクエストにより値が格納されたため、'Contact.all'のキー値が存在することとなります。

Herokuのコンソールからキャッシュをクリアしてみると、再びこの効果を確認することが出来ます。:

    :::term
    $ heroku run console
    >> Rails.cache.clear

## キャッシュの失効

`Contact.all`がキャッシュされるようになりましたが、テーブルの値が変更された時、何が起こるでしょうか？
新たにcontactのレコードを追加し、リストのページに戻ってみて下さい。新たに追加したはずのcontactが表示されないでしょう。
これは、`Contact.all`がキャッシュされるので、古いテーブルの値が格納され、表示されていることが原因となります。
テーブルの値が変更された時に、キャッシュを失効させる方法が必要となります。これは、`Contact`モデルに
フィルターを追加することで対応可能となります。

下記のコードを`app/models/contact.rb`に追加して下さい。:

    :::ruby
    after_save    :expire_contact_all_cache
    after_destroy :expire_contact_all_cache
   
    def expire_contact_all_cache
      Rails.cache.delete('Contact.all')
    end

これらの修正をコミットし、Herokuへプッシュして下さい。テーブルへcontactを格納（追加または更新）するか、contactを
削除する毎に、`Contact.all`のキャッシュのキー値が削除されます。テーブルの値を変更し、`/contacts`のページへ戻る度に、
"Cache misses"のカウントが1ずつ増加しているのが確認出来るでしょう。

## ビルトイン済みのRails Action Cachingについて

上記の例では、キャッシュのフェッチと失効について、詳細な説明を行っています。便利なことに、Railsは、このような機能の
ほとんどをビルトインで提供してくれます。例えば、もし`show`アクションの結果をキャッシュしたいのであれば、
`app/controllers/contacts_controller.rb`内に下記の行を追加して下さい。:

    :::ruby
    caches_action :show

適切にキャッシュを失効させるために、`contacts_controller.rb`内の`update`と`destroy`メソッドの両方へ
下記の行を追加して下さい。

    :::ruby
    expire_action :action => :show

Action Cachingは、ページキャッシュと同じような形で、オブジェクトとビューをキャッシュしますが、
リクエストがアプリケーションスタックにヒットするので、認証のようなものにbeforeフィルターを適用することが出来ます。

さらに理解を深めるために、[Rails Guide on Caching](http://guides.rubyonrails.org/caching_with_rails.html)を
読んで下さい。Railsにビルトインされているアクション、フラグメント等へのキャッシュ機能に関し、素晴らしい情報が記載されています。

## コードについて

このチュートリアルで作成されたアプリケーションの全ソースは、[GitHub][repo]上から、自由にダウンロード可能となっています。

[repo]: https://github.com/mattmanning/memcache-example "Examples Rails app with MemCache"