[Papertrail](http://addons.heroku.com/papertrail) is an [add-on](http://addons.heroku.com) providing hosted log aggregation and management, including real-time tail, search, and alerts on application and platform logs.

[Papertrail](http://addons.heroku.com/papertrail)は、リアルタイムでの追跡、検索、アプリケーションとプラットフォームのログ上のアラートを含む、ホストされたログの集積と管理を提供する[アドオン](http://addons.heroku.com)です。


Adding log management to an application provides truly realtime app visibility, faster troubleshooting, elegant alerting optimized for Heroku, and painless archives. Papertrail is accessible via Web browser, command-line client, and HTTP API.

Logs can be generated from any [language](https://devcenter.heroku.com/categories/language-support) or [buildpack](https://devcenter.heroku.com/articles/buildpacks) and are automatically routed to Papertrail. No code changes are necessary.

## Provisioning the add-on

Papertrail can be attached to a Heroku application via the CLI:

<div class="callout" markdown="1">
A list of all plans available can be found [here](http://addons.heroku.com/papertrail).
</div>

    :::term
    $ heroku addons:add papertrail
    -----> Adding papertrail to sharp-mountain-4005... done, v18 (free)

After attaching the Papertrail add-on, provisioning is automatic. No app changes are needed. 

All app and Heroku output should begin appearing in Papertrail within 10 seconds, and be realtime thereafter. Activation is typically immediate but may take up to 5 minutes to start.

## Accessing logs

Here are four ways to access or open logs:

* [Dashboard](#dashboard) (primary)
* [`heroku` plugin to tail and search](#-plugin-to-tail-and-search)
* [Bookmarkable URL](#bookmarkable-url)
* [Command-line shortcut](#commandline-shortcut)

### Dashboard

<div class="callout" markdown="1">
For more information on the Papertrail dashboard, see [help.papertrailapp.com](http://help.papertrailapp.com/).
</div>

The Papertrail dashboard allows you to tail and search logs and configure the service, such as saving searches and alerts.

To access the dashboard, visit the [Heroku apps web interface](https://dashboard.heroku.com/apps), select the application in question, and then select Papertrail from the Add-ons list.

The dashboard can also be accessed via the CLI:

    :::term
    $ heroku addons:open papertrail
    Opening papertrail for sharp-mountain-4005…

### `heroku` plugin to tail and search

Papertrail provides an optional plugin to tail and search logs from the `heroku` command-line utility. To use it, install Papertrail's [Heroku plugin](https://github.com/papertrail/papertrail-heroku-plugin) on your local workstation(s).

<p class="note">This is optional and runs on your personal workstation(s), not as part of your Heroku app.</p>

    :::term
    $ heroku plugins:install https://github.com/papertrail/papertrail-heroku-plugin

The plugin adds a `heroku pt:logs` command. See [plugin README](https://github.com/papertrail/papertrail-heroku-plugin) for usage.

### Bookmarkable URL

To browse directly to your app's events on Papertrail, use the URL format:

    https://api.heroku.com/myapps/<app name>/addons/papertrail:<plan name>

This URL uses heroku.com single sign-on without needing to navigate heroku.com. For example, for the app `sharp-mountain-4005` which subscribes to `papertrail:choklad`, bookmark this URL:

    https://api.heroku.com/myapps/sharp-mountain-4005/addons/papertrail:choklad

### Command-line shortcut

To open Papertrail's Web interface from the command-line, run `heroku addons:open papertrail`. For example:

    :::term
    $ heroku addons:open --app sharp-mountain-4005 papertrail

Your preferred browser will load Papertrail. To add a `pt` bash alias which does this, run:

    :::term
    $ echo "alias pt='heroku addons:open --app sharp-mountain-4005 papertrail'" >> ~/.bashrc


## Account status

To see account status, access Papertrail via the Dashboard and click the Account menu option.

## Migrating between plans

<div class="note" markdown="1">Application owners should carefully manage the migration timing to ensure proper application function during the migration process.</div>

Use the `heroku addons:upgrade` command to migrate to a new plan. Upgrading and downgrading plans will not affect existing logs other than as necessary to apply the new plan options.

    :::term
    $ heroku addons:upgrade papertrail:newplan
    -----> Upgrading papertrail:newplan to sharp-mountain-4005... done, v18 ($29/mo)
           Your plan has been updated to: papertrail:newplan

## Removing the add-on

Papertrail can be removed via the  CLI.

<div class="warning" markdown="1">This will destroy all associated data and cannot be undone!</div>

    :::term
    $ heroku addons:remove papertrail
    -----> Removing papertrail from sharp-mountain-4005... done, v20 (free)

Before removing Papertrail, a data export can be performed by downloading logs from the Archives page.

## Support

All Papertrail support and runtime issues should be submitted via one of the [Heroku Support channels](support-channels). Any non-support related issues or product feedback is welcome: join [support chat](https://papertrailapp.com/chat), email [support@papertrailapp.com](mailto:support@papertrailapp.com), or visit [help.papertrailapp.com](http://help.papertrailapp.com).