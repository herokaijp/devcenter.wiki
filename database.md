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
いずれのデータベースを選んでもデータベースは常に守られ、
データはあなたのアプリケーションからのみアクセスできます。

## 開発用と製品用

開発用もしくは製品用のデータベースを選択できます。

### Heroku 開発用データベース

[Heroku Postgres](/categories/heroku-postgres) 開発用プランは旧式の共用データベースシステムから置き換わりました。
開発用プランは、Postgres 9.1 で製品用プランと概ね同等の特徴を持っています。
しかし、開発もしくはステージング環境を目的としたものです。

新しいアプリケーションを作るときは自動で開発用データベースがインストールされます。
もし、アプリケーションに DATABASE_URL が定義されていない場合は、
[トラブルシューティング](#troubleshooting)を読んでください。

### Heroku 製品用データベース

製品プランは、スケールアプリケーションに最適です。
製品データベースは、共用データベースに無い多くの特徴を持っています。
それは直接アクセス（psql もしくは native postgres library 経由の）、
ストアドプロシージャ、Postgres 9.1 のサポート等です。

### マイグレーション

プランの変更は、ユーザの管理プロセスとして
[マイグレーションフォーム](migrating-data-between-plans)から簡単にできます。

## データベースに接続し、利用するための URL

Heroku アプリケーションにインストールしたデータベースは、
データベース接続用のユニークな URL を持っています。
データベースの URL は `postgres://username:password@host:port/database_name` という形式です。

URL は [config vars](config-vars) で見れます。
標準の共用データベースの config var 名は、`HEROKU_POSTGRESQL_COLOR_URL` です。

さらにアプリケーションは DATABASE_URL という config var を持っています。
これはあなたの標準のデータベースの URL です。
[`heroku pg:promote`](heroku-postgresql#promotion-and-database-urls) コマンドで DATABASE_URL の値を変更できます。

### 言語仕様リファレンス

postgres に接続する方法は、[サポートする言語](cedar#supported_languages_and_frameworks)ごとに異なるため以下を参照のこと:

* **Ruby:** [Rails](rails3)
* **Python:** [Django](django#database_settings)
* **Node.js:** [Express](nodejs#using_a_postgres_database)
* **Clojure:** [Compojure](clojure-web-application)
* **Java, Scala:** [Overview](connecting-to-relational-databases-on-heroku-with-java), [Play!](database-driven-play-apps)

## バックアップ

[PG Backups](pgbackups) アドオンは、データベースバックアップの保存と管理を簡単にしてくれます。

## インポートとエクスポート

インポートデータにはオプションがたくさんあります。
詳細は [Heroku Postgres へのインポートデータ](import-data-heroku-postgres)の記事を参照して下さい。
データのエクスポートは、[PG Backups](pgbackups) アドオンの利用を推奨します。

## パフォーマンス

※ この節が何を意図して書かれた内容なのか良くわからないので翻訳を放棄します。誰かわかる人居たら翻訳お願いします。

Database performance on Heroku is measured by connections, memory, and CPU Units. Connections are the number of processes (dynos + workers + external connections) which can connect to a database simultaneously. Memory is the amount of physical RAM available to your database; loading your entire database into memory offers significant performance advantages. CPU Units are a measure of the the processor speed and overall IO performance of the underlying machine. 

Note that CPU units are only one measure of database performance. Regardless of which database you choose, each [dyno](dynos) is its own independent grid process. 

## リファレンス

* [Postgres Manual](http://www.postgresql.org/docs/manuals/)
* [Heroku Postgres Devcenter Category](http://devcenter.heroku.com/categories/heroku-postgres)
* [PG Backups](pgbackups)
* [Migrating Data Between Plans](migrating-data-between-plans)

## トラブルシューティング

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