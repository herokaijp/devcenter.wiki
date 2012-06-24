<div class="callout" markdown="1">
Webアプリケーションは、ロードに予期せぬ時間を要するページを、少しばかり抱えてしまうことが良くあります。
Heroku上では、長時間のリクエストがdynoと結びつき、アプリケーションのパフォーマンスに深刻な影響を与えます。
どのページ、どのデータベースが低速なのかを判断するために、[New Relic](newrelic)を使用して下さい。
（Webトランザクションとデータベースのタブを参照して下さい。）
一番時間を要するリクエストを試験してみて下さい。もし、原因が低速なデータベース、またはAPIのトランザクションにあるのであれば、
情報をキャッシュするために、低水準のキャッシュ（例えば、`Rails.cache.read/write/fetch`）を使用して下さい。
</div>

Herokuは、'automagic'のcache-moneyやcache_fuのようなライブラリを使わないことを推奨します。
我々は、容易なキャッシュ解決方法を模索中ですが、満足行くものを見つけ出せていません。
一般的にキャッシュは、アプリケーションに特化した試みです。以下は、Heroku上でRailsアプリを走らせる上で、キャッシュを使い
パフォーマンス向上を計るためのロードマップとなります。

Once you have [configured your application to use memcached](memcache), Rails will automatically use it for both action and fragment caching.

## Page Caching

Rails's [built-in page-caching](http://guides.rubyonrails.org/caching_with_rails.html#page-caching) requires write-access to the file system. As such it does not work on Heroku. However our [Varnish HTTP Cache](http-caching) will accomplish the same thing (and do it amazingly quickly). HTTP caching support is built into every Heroku application and does not require memcached.

Varnish page caching is appropriate for pages that don't require any before_filter logic (typically authentication) and that are the same for all users (i.e. don't have any customized content). As the application owner, you simply need to decide how up-to-date (or out-of-date) you need the page to be. See the [http cache](/articles/http-caching#caching_dynamic_content_by_age) documentation for instructions on how to set it up.

## Action Caching

If your pages requires authentication or other before/after filters, the content can still be cached using rails [built-in action caching](http://guides.rubyonrails.org/caching_with_rails.html#action-caching). Action caching uses (and requires) the [Heroku Memcache add-on](memcache). 

Simply add `caches_action :<action_name>` to your controller to turn on caching for specific actions. If your layout contains dynamic elements (such as your user's name or email address in the header), you can render the layout dynamically while still caching the action's contents. Use the `:layout => false` flag to accomplish this. Finally, you can use the `expire_action` command to remove the action from you cache when new data is written.

The following Rails controller code illustrate these concepts:

    :::ruby
    # products_controller.rb
    class ProductsController < ActionController

      before_filter :authenticate
      caches_action :index
      caches_action :show, :layout => false
      
      def index
        @products = Product.all
      end
      
      def show
        @product = Product.find(params[:id])
      end

      def create
        expire_action :action => :index
      end

    end

(source: [Rails Guides](http://guides.rubyonrails.org/caching_with_rails.html#action-caching))

## Fragment Caching

Fragment caching is a great mechanism for caching widgets or partials in your application. Fragment caching uses (and requires) the [Heroku Memcache add-on](memcache). For example, if your app lists products like this:

    :::ruby
    # index.html.erb
    <%= render :partial => "product", :collection => @products %>
    
    # _product.html.erb
    <div><%= link_to product, product.name %>: <%= product.price%></div>
    <div><%= do_something_comlicated%></div>
    
Then you could easily cache the partial for each individual product with fragment caching. Rails will automatically generate a cache key if you pass it an ActiveRecord object:

    :::ruby
    # _product.html.erb
    <% cache(product) do %> 
       <div><%= link_to product, product.name %>: <%= product.price%></div>
       <div><%= do_something_comlicated%></div>
    <% end %>

Another fragment caching strategy is to cache widgets or other discrete portions of pages that do not need to be refreshed from your live datastore for each new page load. If for example the front page of your website listed top selling products, you could cache this fragment. Let's assume that you want to refresh the information every hour:

    :::ruby
    # index.html.erb
    <% cache("top_products", :expires_in => 1.hour) do %>
      <div id="topSellingProducts">
        <% @recent_product = Product.order("units_sold DESC").limit(20) %>
        <%= render :partial => "product", :collection => @recent_products %>
      </div>
    <% end %>

## Low Level Caching

Low-level caching entails using the `Rails.cache` object directly to cache any information. Use it to store any data that is costly to retrieve and that can afford to be somewhat out-of-date. Database queries or API calls are common uses for this. 

The most efficient way to implement low-level caching is using the `Rails.cache.fetch` method. It will read a value from the cache if it available; otherwise it will execute a block passed to it and return the result:

    >> Rails.cache.fetch('answer')
    ==> "nil"
    >> Rails.cache.fetch('answer') {1 + 1}
    ==> 2
    Rails.cache.fetch('answer')
    ==> 2

Consider the following example. An application has a Product model with a class method returning all out of stock items, and an instance method that looks up the product's price on a competing website. The data returned by these methods would be perfect for low-level caching:

    :::ruby
    # product.rb
    
    def Product.out_of_stock
      Rails.cache.fetch("out_of_stock_products", :expires_in => 5.minutes) do
        Product.all.joins(:inventory).conditions.where("inventory.quantity = 0")
      end
    end
    
    def competing_price
      Rails.cache.fetch("/product/#{id}-#{updated_at}/comp_price", :expires_in => 12.hours) do
        Competitor::API.find_price(id)
      end
    end

Notice that in this final example, we generated a cache-key based on the model's id and update_at attributes. This is a common convention and has the benefit of invalidating the cache whenever the product is updated. In general when you use low-level caching for instance level information you need to generate a cache key.

Further Reading
------------

* [Caching with Rails](http://guides.rubyonrails.org/caching_with_rails.html) by RailsGuides
* [Scaling Rails](http://railslab.newrelic.com/scaling-rails) by New Relic