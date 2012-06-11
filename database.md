Heroku provides each app with a full-featured [Postgres
database](http://postgresql.org/). 

There are [multiple database packages to choose from](http://heroku.com/pricing),
and you can change plans at any time. Database redundancy and failover is managed by Heroku's infrastructure regardless of plan. All databases include Heroku's [Continuous Protection](heroku-postgres-documentation#continuous_protection) feature.

You can have multiple Heroku Postgres databases attached to a single Heroku app, but only one shared database. Regardless of which database you choose, your data is always protected, accessible only by your own application.

Shared vs. Development vs. Production
--------------------

Heroku offers you the choice of running a development or production database. 

### Shared Database
The `shared-database` add-on is suitable for development and staging applications. It runs Postgres 8.3. We recommend using the new, beta dev plan instead of the shared database.

Most new apps created on Heroku automatically have a shared database installed. See the [troubleshooting section](#troubleshooting) if `DATABASE_URL` is not defined in your app.

### Heroku Postgres Dev databases
The [Heroku Postgres](/categories/heroku-postgres) dev plan, currently in beta, will replace the older shared database system. It runs Postgres 9.1 and offers almost complete feature parity with the production plans, but is intended for development and staging application. 

For more information read the [Heroku Postgres Dev Plan](heroku-postgres-dev-plan) article.

### Heroku Postgres Production databases
Production plans are suitable for production scale applications. In addition, the production databases offer a number of advantages over shared, including direct access (via psql or any native postgres library), stored procedures, and Postgres 9.1 support.


### Migrating
[Migrating](migrating-data-between-plans) from a shared to a Heroku Postgres database or between plans is a simple, user-managed process.

Connecting and using Database URLs
----------------------------------

Each database installed on a Heroku app has a unique database URL which can be used by your app to connect to that database. Database URLs take the format `postgres://username:password@host:port/database_name`.

The URLs are viewable and accessible through [config vars](config-vars). The config var name for the default shared database is `SHARED_DATABASE_URL`. 

In addition, each app has a `DATABASE_URL` config var; this is the the database that represents your default database. You can change which database is set to `DATABASE_URL` with the [`heroku pg:promote`](heroku-postgresql#promotion-and-database-urls) command.

### Language-specific references

Connecting to postgres varies between each of Heroku's [supported languages](cedar#supported_languages_and_frameworks):

* **Ruby:** [Rails](rails3)
* **Python:** [Django](django#database_settings)
* **Node.js:** [Express](nodejs#using_a_postgres_database)
* **Clojure:** [Compojure](clojure-web-application)
* **Java, Scala:** [Overview](connecting-to-relational-databases-on-heroku-with-java), [Play!](database-driven-play-apps)

Backups
-------

The [PG Backups](pgbackups) add-on lets you easily capture and manage backups for your databases. It has basic plans for one-off captures. For production databases it also has automatic daily backup plans.

Importing and Exporting
-----------------------

There are many options for importing data; please see the [Importing Data into Heroku Postgres](import-data-heroku-postgres) article. The preferred way to export data is through the [PG Backups](pgbackups) add-on.

Performance
-----------

Database performance on Heroku is measured by connections, memory, and CPU Units. Connections are the number of processes (dynos + workers + external connections) which can connect to a database simultaneously. Memory is the amount of physical RAM available to your database; loading your entire database into memory offers significant performance advantages. CPU Units are a measure of the the processor speed and overall IO performance of the underlying machine. 

Note that CPU units are only one measure of database performance. Regardless of which database you choose, each [dyno](dynos) is its own independent grid process. 

References
----------

* [Postgres Manual](http://www.postgresql.org/docs/manuals/)
* [Heroku Postgres Devcenter Category](http://devcenter.heroku.com/categories/heroku-postgres)
* [PG Backups](pgbackups)
* [Migrating Data Between Plans](migrating-data-between-plans)

Troubleshooting
---------------

### No Shared Database or no DATABASE_URL

Not all buildpacks provision a shared database by default. However, you can still add one at any time.

If your shared database is missing, it will not be listed by `heroku addons`.

    :::term
    $ heroku addons                                                                                                                                               
    ssl:piggyback

Adding the shared-database add-on is done with `addons:add`

    :::term
    $ heroku addons:add shared-database                                                                                                                          
    ----> Adding shared-database to sushi... done, v3 (free)
    $ heroku addons --app high-moon-8678                                                                                                                                               
    shared-database:5mb
    ssl:piggyback

### Invalid operator

    :::term
    PGError: ERROR:  operator does not exist: character varying = integer

**Cause:** Postgres is more sensitive with data types than MySQL or SQlite. Postgres will check and throw errors when an operator is applied to an unsupported data type. For instance, you can't compare strings with integers without casting.

**Solution:** Make sure the operator is adequate for the data type.

### Table doesn't exist

    :::term
    PGError: ERROR: relation "documents" does not exist

**Cause:** This is the standard message displayed by Postgres when a table doesn't exist. That means your query is referencing a table that is not on the database.

**Solution:** Make sure your migrations ran normally, and that you're referencing a table that exists.


### Cannot change column type

    :::term
    PGError: ERROR: column "verified_at" cannot be cast to type "date"

**Cause:** Postgres doesn't know how to cast all the rows in that table to the
specified type. Most likely it means you have an integer or a string in that
column.

**Solution:** Inspect your records and make sure they can be converted to the new
type.