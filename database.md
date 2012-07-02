[原文](https://devcenter.heroku.com/articles/database)
***
Postgres
----------

Heroku はフル機能の [Postgres データベース](http://postgresql.org/) をアプリケーションに提供します。

複数の[データベースパッケージをフォーム](http://heroku.com/pricing)で選べますし、
プランはいつでも変更できます。
Heroku はプランに関係なく冗長性とフェイルオーバーの機能を提供します。
全てのデータベースは[継続的プロテクション](heroku-postgres-documentation#continuous_protection)という特徴を持っています。

複数の Postgres データベースを１つの Heroku アプリケーションに割り当てられます。 
しかし、共用データベースは１つだけです。 
いずれのデータベースを選んでもデータベースは常に守られ、
データはあなたのアプリケーションからのみアクセスできます。

## 共用と開発用と製品用

開発用もしくは製品用のデータベースの選択を薦めます。

### 共用データベース

共用プランは、開発もしくはステージング環境に最適です。
Postgres 8.3 が動いています。共用データベースの変わりに新しい開発プランを薦めます。

Heroku のアプリケーション は、自動で共用データベースを持っています。
もしもアプリケーションに DATABASE_URL が定義されていない場合は、[トラブルシューティング](#troubleshooting)を見てください。

### Heroku 開発用データベース

[Heroku Postgres](/categories/heroku-postgres) 開発用プランは現在ベータ版ですが、そのうち共用データベースに置き換わります。
開発用プランは、Postgres 9.1 で製品用プランと概ね同等の特徴を持っています。
しかし、開発もしくはステージング環境を目的としたものです。

詳細は [Heroku Postgres 開発用プラン](heroku-postgres-dev-plan)の記事を参照してください。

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