You can use the `ruby` keyword of your app's `Gemfile` to specify a particular version of Ruby.

    # Gemfile
    source "https://rubygems.org"
    ruby "1.9.3"
    ...h

When you commit and push to Heroku you'll see that Ruby `1.9.3` is detected:

    -----> Heroku receiving push
    -----> Ruby/Rack app detected
    -----> Using Ruby version: 1.9.3
    -----> Installing dependencies using Bundler version 1.2.0.pre
    ...

You'll need to upgrade to bundler `1.2.0.pre` or higher to use the `ruby` keyword.

Please see our [ruby support](ruby-support#ruby_versions) document for a list of available versions supported.

## Troubleshooting

### Migration
Applications that migrate to a non-default version of Ruby should have `bin` be the first entry in their `PATH` config var. This var's current value can be determined using `heroku config`.

    :::term
    $ heroku config -s | grep PATH
    PATH=vendor/bundle/ruby/1.9.1/bin:/usr/local/bin:/usr/bin:/bin

If absent or not the first entry, add `bin:` to the config with `heroku config:add`.

    :::term
    $ heroku config:add PATH=bin:vendor/bundle/ruby/1.9.1/bin:/usr/local/bin:/usr/bin:/bin

If the `PATH` is set correctly you will see the expected version by running `heroku run "ruby -v"`.

If the `PATH` is not setup correctly, you might see this error:

    Your Ruby version is 1.9.2, but your Gemfile specified 1.9.3

### Bundler
If you're using a Bundler version less than `1.2.0.pre` you'll see the following error:

    undefined method `ruby' for #<Bundler::Dsl:0x0000000250acb0> (NoMethodError)

You'll need to upgrade to Bundler `1.2.0.pre` locally to take advantage of the 'ruby' dsl.

    gem install bundler --pre

### `RUBY_VERSION` config variable deprecation
This means using the config variable `RUBY_VERSION` is now deprecated. If you're using this please move over to Gemfile specification described above. Please note that the Gemfile specification doesn't use patchlevels. See the [supported versions](ruby-support#ruby_versions) section for the reasoning.
