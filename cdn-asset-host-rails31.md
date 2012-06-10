Web Usability isn't just about the User Interface: a large component of usability is speed. On the web, that translates to page load time performance. While focusing on your application code is important, there are many quick win improvements that can be made to the User Interface to dramatically speed up page loads.

Using a Content Delivery Network (CDN) optimises the delivery of static assets on your site. This allows us to offload all requests for these static assets off of your web dynos, which in turn will free those dynos to handle more requests for dynamic content.

With a Rails 3.1 application on Heroku Cedar when you `git push heroku` your assets will all be pre-compiled as part of the deploy process by using the rake task `bundle exec rake assets:precompile`.

This article will show you how to use the  [asset_sync](https://github.com/rumblelabs/asset_sync) gem for a one-step process to push your Rails 3.1 compiled assets into a CDN.

<p class="note" markdown="1">
For simpler, but less performant, in-application static asset caching see the [Rack::Cache and memcached in Rails 3.1+](rack-cache-memcached-static-assets-rails31) article.
</p>

Installation
------------

Add the gem into your `Gemfile`:

    :::ruby
    gem "asset_sync"

Install:

    :::term
    $ bundle install

Configuration
-------------

[Sign up for an S3 account](http://aws.amazon.com/s3/) if you don't already have one, then add your credentials as [config vars](config-vars):

    :::term
    $ heroku config:add FOG_PROVIDER=AWS AWS_ACCESS_KEY_ID=xxx AWS_SECRET_ACCESS_KEY=yyy

You also need to chose a bucket name. Typically this will be something like yourappname-assets. If the bucket doesn't exist yet you should sign in to the [AWS Management Console](http://aws.amazon.com/console/) and create it first.

    :::term
    $ heroku config:add FOG_DIRECTORY=yourappname-assets

In `config/environments/production.rb`, set your `asset_host`:

    :::ruby
    config.action_controller.asset_host = "https://#{ENV['FOG_DIRECTORY']}.s3.amazonaws.com"

Make sure you're using the Rails [AssetTagHelper](http://api.rubyonrails.org/classes/ActionView/Helpers/AssetTagHelper.html) methods (like `image_tag`). This will ensure all of your assets will reference the new asset host.

If you are using an S3 region other than the default (United States) make sure to check out all the configuration options for the initializer in the full documentation on Github [asset_sync](https://github.com/rumblelabs/asset_sync).

Syncing assets
--------------

After deploying your app via `git push heroku master`, you can sync your assets.  You may run this before or after running your database migrations.

    :::term
    $ heroku run rake assets:precompile
    Running rake assets:precompile attached to terminal... up, run.2
    Uploading: assets/application-a552e1db33b8be6a42eedf1261916f3c.js
    Uploading: assets/jquery-8a50feed8d29566738ad005e19fe1c2d.min.js.gz
    Uploading: assets/jquery-ui-7e33882a28fc84ad0e0e47e46cbf901c.min.js.gz
    Uploading: assets/rails-bd9ad5a560b5a3a7be0808c5cd76a798.png
    Uploading: assets/application-a552e1db33b8be6a42eedf1261916f3c.js.gz
    Uploading: assets/jquery-8a50feed8d29566738ad005e19fe1c2d.min.js
    Uploading: assets/application-ccb8034635849c44627859332fda6a01.css
    Uploading: assets/jquery-ui-7e33882a28fc84ad0e0e47e46cbf901c.min.js
    Uploading: assets/application-ccb8034635849c44627859332fda6a01.css.gz
    Uploading: assets/manifest.yml
    Done.

Your assets will be compiled on Heroku and then synced up to your S3 bucket.

Staging/production
------------------

If you have multiple deploys of your app (most commonly, staging and production) you should set each app to have its own `FOG_DIRECTORY`.  For example:

    $ heroku config:add FOG_DIRECTORY=yourappname-assets --remote production
    $ heroku config:add FOG_DIRECTORY=yourappname-assets-staging --remote staging

[Read more about Git remotes and staging/production deploys of your app.](multiple-environments)

SSL Support
-----------

Conditional asset hosts may be used for sites served with both SSL and non-SSL assets:

    :::ruby
    config.action_controller.asset_host = Proc.new do |source, request|
      method = request.ssl? ? "https" : "http"
      "#{method}://#{ENV['FOG_DIRECTORY']}.s3.amazonaws.com"
    end

CDN Support
-----------
    
Large sites that want to maximize their speed may be using [Cloudfront](http://aws.amazon.com/cloudfront/), so enter your Cloudfront host:

    :::ruby
    config.action_controller.asset_host = "http://yourhost.cloudfront.net"

Local Testing
-------------

You can also sync your assets from your local machine by setting your config values as environment variables.

    :::term
    $ export AWS_ACCESS_KEY_ID=xxx export AWS_SECRET_ACCESS_KEY=yyy
    $ export FOG_DIRECTORY=yourapp-dev-assets

Then compile and sync your assets:

    :::term
    $ bundle exec rake assets:precompile
    Uploading: assets/application-9f98b53212a48cc52bc1db6f3031e546.css
    Uploading: assets/application-9f98b53212a48cc52bc1db6f3031e546.css.gz
    Done.

Booting up your local Rails app should now show all of the assets loading off the remote asset host. (Once you know everything is working you may want to revert your development environment config to not use an external asset host. Otherwise this will require running the compile task after each change to CSS and JavaScript).

Asset References in CSS / JS
----------------------------

If you are using background image references in your *CSS* you will need some additional configuration to ensure those also reference the new asset host. Our approach is to use the new *multiple asset pre-processor* support. 

For example, the file `app/assets/master.css`:

    :::css
    .selector {
      background: url('logo.png');
    }

Would become `app/assets/master.css.erb`:

    :::css
    .selector {
      background: url(<%= asset_path 'logo.png' %>);
    }

Results
-------

Visit your app in your browser.  If you open the **Resources** tab in the Safari or Google Chrome developer you can see that the app is now serving assets from S3.

You can also do some ad-hoc benchmarks to see the difference in speed from our original and new asset host:

    :::term
    $ time curl http://my-domain.org/assets/logo.png > /dev/null

    $ time curl http://my-bucket.s3.amazonaws.com/assets/logo-f3626b3c07a87edb678237aa63edb414.png > /dev/null

Advanced Configuration
----------------------

There are additional features available in asset_sync, not covered in this article.  Read the [full documentation](https://github.com/rumblelabs/asset_sync) to learn about:
	
* Support for Rackspace
* Multi-region support
* Automatic gzip compression
* Flags for keeping or deleting previously compiled files
* Additional configuration options