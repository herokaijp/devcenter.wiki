You can manage your add-ons either through the [command line interface](heroku-command) or through the the web console.  

Using the command line interface
---------------

You can view your current add-ons within an app with the `heroku addons` command.

    :::term
    $ heroku addons
    newrelic:gold
    heroku-postgresql:dev

### Adding an add-on:

    :::term
    $ heroku addons:add newrelic:standard
    Adding newrelic:standard to myapp...done.

### Removing an add-on:

    :::term
    $ heroku addons:remove newrelic:standard
    Removing newrelic:standard from myapp...done.

### Upgrade an add-on:

    :::term
    $ heroku addons:upgrade newrelic:professional
    Upgrading newrelic:professional to myapp... done.

### Open an add-on dashboard 

    :::term
    $ heroku addons:open newrelic
    Opening newrelic:professional for myapp.

Using the web console
---------------

### List installed add-ons
To see a list of currently installed add-ons for any application, visit [my apps](http://heroku.com/myapps), and click on the name of the app.  Click the "Add-Ons" button in the upper right corner to see a drop down list of all installed add-ons for that application.

<img src="https://s3.amazonaws.com/heroku.devcenter/heroku_assets/4-original.jpg" alt="" />

### Add an add-on
Visit the [add-on catalog](http://addons.heroku.com) to find and install add-ons.

### Configuring an add-on
From the add-on drop down, click on the desired add-on.  This will take you to a configration page that allows you to change the settings for the add-on.