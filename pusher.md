Pusher lets you push events to browsers over a WebSocket via a simple API call. To install Pusher as an addon to Heroku, simply follow the steps below. You can also [sign up](https://app.pusherapp.com/accounts/sign_up) to the service directly.
  
Lets say you want to "pusherise" an existing Rails 3 app. We'll assume you've already [created your app on Heroku](http://docs.heroku.com/quickstart).

## Install Pusher Gem

Start by installing the pusher gem, or adding it to your [Gemfile](http://docs.heroku.com/bundler).

    :::term
    $ gem install pusher
    
## Install addon

    :::term
    $ heroku addons:add pusher:sandbox
  
## Configure for local use

Get your '__development__' Pusher credentials for your local app:

<p>
<img src="https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/40-original.jpg" alt="Heroku panel" />
<!-- img src="http://pusher.com/images/heroku/heroku-panel-1.png" alt="Heroku panel" / -->
</p>

<p>
<img src="https://s3.amazonaws.com/heroku.devcenter/heroku_assets/images/41-original.jpg" />
<!--img src="http://pusher.com/images/heroku/heroku-panel-2.png" alt="Heroku panel" / -->
</p>

Configure your app for __development__ mode only. In Rails, this would go in `config/environments/development.rb`:

    :::ruby
    require 'pusher'

    Pusher.app_id = 2558
    Pusher.key = 'YOUR_KEY'
    Pusher.secret = 'YOUR_SECRET'

## Production credentials

Pusher will automatically be configured to use your '__heroku__' application when you deploy it as long as the gem is in your `Gemfile`:

    :::ruby
    gem 'pusher'

## Verifying your set up

## Set up a view

In one of your templates, you will now need to configure a Pusher connection for your javascript. The following subscribes to a channel called 'test_channel' and listens for the 'greet' event:

    :::html
     <script src="http://js.pusher.com/<%= APP_CONFIG[:current_js_version] %>/pusher.min.js"></script>
     <script type="text/javascript">
     var pusher = new Pusher('<%= Pusher.key %>'); // uses your API KEY
     var channel = pusher.subscribe('test_channel');
     channel.bind('greet', function(data) {
       alert(data.greeting);
     });
     </script>

## Triggering events

In your Rails controllers, you now can trigger events that your connected clients will receive. This is relatively simple:

    :::ruby
    Pusher['test_channel'].trigger('greet', {
      :greeting => "Hello there!"
    })
    
Now every time you push to Heroku your app will be automatically configured to use the "heroku" app created in your Pusher panel. 

## Going further

Hopefully this has given you a taste of the great stuff you can do with Pusher. We recommend having a look through our [Pusher documentation](http://pusher.com/docs) to get an idea of what else is available.

In particular, the section on [Debugging](http://pusher.com/docs/debugging) is particularly useful. Remember that you have access to your dashboard from within Heroku's panel.