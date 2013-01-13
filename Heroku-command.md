## Installing the Heroku CLI

Set up your local workstation with the Heroku command-line client and the Git revision control system by installing the [Heroku Toolbelt](http://toolbelt.herokuapp.com/).

## Logging in

You will be asked to enter your Heroku credentials the first time you run a command; after the first time, your email address and an API token will be saved to `~/.netrc` for future use. For more information, see [Heroku CLI Authentication](http://devcenter.heroku.com/articles/authentication)

It's generally a good idea to login and add your public key immediately after installing the
heroku toolbelt so that you can use git to push or clone Heroku app repositories:

    :::term
    $ heroku login
    Enter your Heroku credentials.
    Email: joe@example.com
    Password: 
    Uploading ssh public key /Users/joe/.ssh/id_rsa.pub

<div class="callout" markdown="1">
Autoupdate was added to the Toolbelt in version 2.32.0. If you have an older version, please [reinstall the Toolbelt](https://toolbelt.heroku.com).
</div>

## Staying up to date

The Heroku Toolbelt will automatically keep itself up to date.

#### How it works

When you run a `heroku` command, a background process will be spawned that checks a URL for the latest available version of the CLI. If a new version is found, it will be downloaded and stored in `~/.heroku/client`. This background check will happen at most once every 5 minutes.

The `heroku` binary will check for updated clients in `~/.heroku/client` before loading the system-installed version.