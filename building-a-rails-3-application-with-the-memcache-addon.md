webアプリケーションへキャッシュを追加することにより、劇的にパフォーマンスを改善することが出来ます。
複雑なDBへの問い合わせ結果や、高度な計算処理、外部リソースへの時間の要するコール、これらの結果は、
高速にO(1)のルックアップでアクセス可能となるシンプルなキー値へアーカイブすることが出来ます。

<div class="callout" markdown="1">
Rails 3.1でStatic asset caching　＋　Rack::Cacheを使う場合の概要は、<a href="/herokaijp/devcenter/wiki/rack-cache-memcached-static-assets-rails31">[こちらの記事]</a>にあります。
</div>

このチュートリアルでは、シンプルなRails 3.2アプリケーションをクリエートし、Herokuへディプロイ、そして高度なクエリーの結果をキャッシュするために[Memcache Add-on](/wiki/memcache)を使用することで学んで行きます。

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
  The `Rails.cache.fetch` method takes a key argument and a block. If the key is present, then the corresponding value is returned. If not, the block is executed and the value is stored with the given key, then returned.
</div>

In `app/models/contact.rb`, add the following method:

    :::ruby
    def self.all_cached
      Rails.cache.fetch('Contact.all') { all }
    end

In `app/controllers/contacts_controller.rb` change

    :::ruby
    @contacts = Contact.all

to

    :::ruby
    @contacts = Contact.all_cached

Let's also display some statistics on the index page. Add the following line to the `index` method in `app/controllers/contacts_controller.rb`:

    :::ruby
    @stats = Rails.cache.stats.first.last

And add the following markup to the bottom of `app/views/contacts/index.html.erb`:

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

Commit the results and push to Heroku. Refresh the `/contacts` page and you'll see "Cache misses: 1". This is because you attempted to fetch the 'Contact.all' key, but it wasn't present.  Refresh again and you'll now see "Cache hits: 1".  This time the 'Contact.all' key was present because it was stored during your previous request.

You can see this effect again if you clear the cache at the heroku console:

    :::term
    $ heroku run console
    >> Rails.cache.clear

## Expiring the cache

Now that `Contact.all` is cached, what happens when that table changes? Try adding a new contact and returning to the listing page. You'll see that your new contact isn't displayed. Since `Contact.all` is cached, the old value is still being served. You need a way of expiring cache values when something changes.  This can be accomplished with filters in the `Contact` model.

Add the following code to `app/models/contact.rb`:

    :::ruby
    after_save    :expire_contact_all_cache
    after_destroy :expire_contact_all_cache
   
    def expire_contact_all_cache
      Rails.cache.delete('Contact.all')
    end

Commit these changes and push to Heroku. Now you can see that every time you save (create or update) or destroy a contact, the `Contact.all` cache key is deleted. Every time you make one of these changes and return to `/contacts`, you should see the "Cache misses" count get incremented by 1.

## Built-in rails action caching

The examples above explain how to fetch and expire caches explicitly. Conveniently, Rails builds in much of this functionality for you.  If you want to cache the results of the `show` action, for example, add the following line in `app/controllers/contacts_controller.rb`:

    :::ruby
    caches_action :show

For proper expiration, add the following line in both the the `update` and `destroy` methods in `contacts_controller.rb`

    :::ruby
    expire_action :action => :show

Action caching stores objects and views in a very similar to page caching, but requests actually hit the application stack so that before filters can be applied for things like authentication.

For further reading, the [Rails Guide on Caching](http://guides.rubyonrails.org/caching_with_rails.html) has excellent information on action, fragment, and other types of caching built into Rails.

## Code

The full source of the application built in this tutorial is freely available for download on [GitHub][repo].

[repo]: https://github.com/mattmanning/memcache-example "Examples Rails app with MemCache"