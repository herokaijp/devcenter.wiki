The [Heroku Cedar stack](cedar) is capable of running Ruby applications across a variety of Ruby runtimes and includes support for framework-specific workflows.

This document describes the general behavior of the Cedar stack as it relates to the recognition and execution of Ruby applications. For framework specific tutorials please see:

* [Getting Started with Ruby on Heroku/Cedar](http://devcenter.heroku.com/articles/ruby)
* [Getting Started with Rails 3.0 on Heroku/Cedar](http://devcenter.heroku.com/articles/rails3).

## General support

The following support is provided, irrespective of the type of Ruby application deployed.

### Activation

The Heroku Ruby Support will be applied to applications only when the application has a `Gemfile` in the root directory. Even if an application has no gem dependencies it should include an empty `Gemfile` to document that your app has no gem dependencies.

Particular actions, documented in subsequent sections, are taken depending on the type of application deployed, which is determined by the following rules:

* Presence of `Gemfile` indicates a Ruby application
* Presence of `config.ru` indicates a Rack application
* Presence of `config/environment.rb` indicates a Rails 2 application
* Presence of `config/application.rb` containing the string `Rails::Application` indicates a Rails 3 application

### Libraries

The following libraries are used by the platform for managing and running Ruby applications and cannot be specified.

* Bundler v1.2.0.pre: Application dependency resolution and management.

### Environment

The following environment variables will be set:

* `GEM_PATH` => "vendor/bundle/1.9.1"
* `LANG` => "en-us"
* `PATH` => "bin:vendor/bundle/1.9.1/bin:/usr/local/bin:/usr/bin:/bin"

`GEM_PATH` is set to the bundler gem vendor directory.

### Process types

The following two process types are always made available:

    rake: bundle exec rake
	console: bundle exec irb

### Build behavior

When an application is deployed, the build phase configures the underlying Rack or Rails application to use the provisioned database if a `config` directory exists, and a `RAILS_ENV` or `RACK_ENV` environment variable is present.  Under these conditions, a `database.yml` file will be created .  If a `database.yml` file already exists, it will be replaced.  The `database.yml` file is created as Ruby code that dynamically creates its output by parsing the `DATABASE_URL` environment variable.

## Ruby versions

Please see our [Ruby Versions](ruby-versions) document for instructions on how to specify your ruby version.

Heroku supports the following Ruby versions:

* `1.9.2`
* `1.9.3`

You will get the latest available patchlevel for each version. If your `Gemfile` does not contain a `ruby` entry, you will get the Cedar stack default of `1.9.2-p290`.

## Ruby applications

Pure Ruby applications, such as headless processes and evented web frameworks like Goliath, are fully supported on Cedar.

### Activation

When a deployed application is recognized as a pure Ruby application, Heroku responds with `-----> Ruby app detected`.

    :::term
    $ git push heroku master
    -----> Ruby app detected

### Add-ons

A shared database add-on is provisioned if the Ruby application has the `pg` gem in the `Gemfile`.  This  populates the `DATABASE_URL` environment var.  

### Process types

No default `web` process type is created if a pure Ruby application is detected.  


## Rack applications

Rack applications behave like Ruby applications, with the following additions.

### Activation

A root-level `config.ru` file specifies the existence of a Rack application. Applications recognized as Rack apps are denoted with a `-----> Ruby/Rack app detected` at deploy-time.

    :::term
    $ git push heroku master
    -----> Ruby/Rack app detected

### Environment

The following additional environment variable will be set:

* `RACK_ENV` => "production"

### Add-ons

A shared database add-on is provisioned if the Rack application has the `pg` gem in the `Gemfile`.  This  populates the `DATABASE_URL` environment variable.

### Process types

A default `web` process type is added.  If the deployed application bundles the `thin` gem, then it's defined as follows:

    web: bundle exec thin start -R config.ru -e $RACK_ENV -p $PORT

Otherwise it's defined as:

	web: bundle exec rackup config.ru -p $PORT

## Rails 2.x applications

### Activation

Applications containing a `config/environment.rb` file will be treated as Rails 2 web apps.  Applications recognized as Rails 2.x apps are denoted with a `-----> Ruby/Rails app detected` at deploy-time.

    :::term
    $ git push heroku master
    -----> Ruby/Rails app detected

### Environment

The following additional environment variable will be set:

* `RAILS_ENV` => "production"
* `RACK_ENV` => "production"

### Add-ons

A shared database add-on will be provisioned. This populates the `DATABASE_URL` environment variable.

### Process types

A default `web` process type is added.  If the deployed application bundles the `thin` gem, then it's defined as follows:

    web: bundle exec thin start -e $RAILS_ENV -p $PORT

Otherwise it's defined as:

	web: bundle exec ruby script/server -p $PORT

Two additional process types are declared:

	worker: bundle exec rake jobs:work
	console: bundle exec script/console

### Other

A single plugin is automatically installed in all applications deployed:  [rails\_log\_stdout](https://github.com/ddollar/rails_log_stdout/blob/master/init.rb).  This plugin ensures that all logs are redirected to `stdout`, enabling [Logplex](logging) to capture events.

## Rails 3.x applications

Support for Rails 3.x apps is just like the support for Rails 2.x apps, with the following changes.

### Activation

Applications with a `config/application.rb` file containing the string `Rails::Application` will be treated as Rails 3.x web apps. Apps recognized as Rails 3.x apps are denoted with a `-----> Ruby/Rails app detected` at deploy-time.  

    :::term
    $ git push heroku master
    -----> Ruby/Rails app detected

### Add-ons

A shared database add-on will be provisioned. This populates the `DATABASE_URL` environment variable.

### Process types

A default `web` process type is added.  If the deployed application bundles the `thin` gem, then it's defined as follows:

    web: bundle exec thin start -R config.ru -e $RACK_ENV -p $PORT

Otherwise it's defined as:

	web: bundle exec rails server -p $PORT

A `console` process type is defined:

    console: bundle exec rails console

### Compile phase

As a final task in the compilation phase, the `assets:precompile` Rake task is executed. This will compile all assets and put them in your public directory. For more information refer to [Rails 3.1+ Asset Pipeline on Heroku Cedar](http://devcenter.heroku.com/articles/rails3x-asset-pipeline-cedar).

### Other

A static assets plugin is automatically installed:  [rails3\_serve\_static\_assets](https://github.com/pedro/rails3_serve_static_assets).  This plugin lets the web process serve static assets.