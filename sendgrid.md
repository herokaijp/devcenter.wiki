<div class="callout" markdown="1">
Adding this add-on will instantly setup your Rails app to send emails using ActionMailer. Check the [usage instructions below](#usage) if you're not using Rails or if you're using another framework to send emails.
</div>

[Sendgrid](http://www.sendgrid.com/) offers a modern, API driven approach to SMTP delivery. Currently there are several offers available for Heroku users: Sendgrid starter, a free alternative for apps sending up to 200 messages a day - and several paid plans, for apps with a high volume of emails.

Sendgrid free
--------------

To enable free Sendgrid add-on, simply run:

    :::term
    $ heroku addons:add sendgrid:starter
    Adding sendgrid:starter to myapp...done.

The basic account allows you to send up to 200 emails per day.

Paid plans
--------------------

Increasing your outgoing email capability is equally simple. To activate one of the paid Sendgrid add-ons:

    :::term
    $ heroku addons:add sendgrid:bronze
    Adding sendgridbronze to myapp...done.

Bronze will bump your limit to 40,000 emails per month. [Other plans](http://addons.heroku.com/sendgrid) with more capacity are also available.

## Ruby / Rails

<div class="callout" markdown="1">
SendGrid **requires** you to setup the From: address when sending emails. Without it, their SMTP servers will throw exceptions.
</div>

If you're not using Rails and ActionMailer, or you are using the Cedar [stack](http://devcenter.heroku.com/articles/stack), you will need to setup your email framework manually; check out examples below.

If your Rails app is using ActionMailer and running on the Bamboo stack, Heroku will automatically configure your app on `git push` after the add-on is installed.

### ActionMailer

Note that a plugin to automatically configure ActionMailer for Rails is installed on our Bamboo stack. The following settings are necessary on Cedar, or for non-Rails apps using ActionMailer on Bamboo.

#### config/initializers/mail.rb
--------------------------------

    :::ruby
    ActionMailer::Base.smtp_settings = {
      :address        => 'smtp.sendgrid.net',
      :port           => '587',
      :authentication => :plain,
      :user_name      => ENV['SENDGRID_USERNAME'],
      :password       => ENV['SENDGRID_PASSWORD'],
      :domain         => 'heroku.com'
    }
    ActionMailer::Base.delivery_method ||= :smtp

### Pony

We encourage developers to take a look at [Pony](http://github.com/benprew/pony) for something simpler than ActionMailer, yet more convenient than net/smtp.

    :::ruby
    Pony.options = {
      :via => :smtp,
      :via_options => {
        :address => 'smtp.sendgrid.net',
        :port => '587',
        :domain => 'heroku.com',
        :user_name => ENV['SENDGRID_USERNAME'],
        :password => ENV['SENDGRID_PASSWORD'],
        :authentication => :plain,
        :enable_starttls_auto => true
      }
    }

### Mail

    :::ruby
    Mail.defaults do
      delivery_method :smtp, {
        :address => 'smtp.sendgrid.net',
        :port => '587',
        :domain => 'heroku.com',
        :user_name => ENV['SENDGRID_USERNAME'],
        :password => ENV['SENDGRID_PASSWORD'],
        :authentication => :plain,
        :enable_starttls_auto => true
      }
    end

## Node.js

<div class="callout" markdown="1">
The sendgrid npm module is fully tested and verified to work on the Cedar stack.
</div>

SendGrid has a Node.js package that is written and maintained by two
core engineers. The code is open source and available on [Github](http://github.com/sendgrid/sendgrid-nodejs).

#### package.json
-----------------

    :::javascript
    {
      "name": "node-sendgrid-example",
      "version": "0.0.1",
      "dependencies": {
        "express": "2.2.0",
        "sendgrid": "0.2.1",
      }
    }

    :::javascript
    var SendGrid = require('sendgrid').SendGrid;
    var sendgrid = new SendGrid(
      process.env.SENDGRID_USERNAME,
      process.env.SENDGRID_PASSWORD
      )
    sendgrid.send({
      to: 'recipient@example.com',
      from: 'sender@example.com',
      subject: 'Hello World',
      text: 'Sending email with NodeJS through SendGrid!'
    });

Full documentation of all the features of SendGrid's Node.js package can
be found on [Github](http://github.com/sendgrid/sendgrid-nodejs)

### Other frameworks

Sendgrid has [a large repository of examples](http://docs.sendgrid.com/documentation/get-started/integrate/) for using Sendgrid across multiple languages and frameworks. If your framework is not listed below, we recommend checking out this page.

Generally speaking, any email framework supporting SMTP and plain authentication can be used with Sendgrid. Configure your email framework to use the server smtp.sendgrid.net and the appropriate port for your connection method, as follow:

* 25 or 587 for TLS/plain connections
* 465 for SSL connections

The SMTP username and password are stored in the ENV vars, as you can see in the examples above. To verify that the variables are set use the `heroku config` command.

### Community resources

* [Heroku Client Plugin](http://github.com/hone/heroku-sendgrid-stats) - get stats on your sendgrid usage.