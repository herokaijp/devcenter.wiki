<!-- This document describes the general behavior of the Cedar stack as it
relates to the recognition and execution of Node.js applications. For
a more detailed explanation of how to deploy an application, see: -->

このドキュメントでは、Node.js アプリケーションの認識と実行に関する  Cedar スタックの
一般的な振る舞いを記述します。アプリケーションをデプロイする方法の詳細な説明は、以下を
参照して下さい。

* [Getting Started with Node.js on Heroku/Cedar](http://devcenter.heroku.com/articles/nodejs)

## Activation

<!-- The Heroku Node.js Support is applied only when the application has a `package.json` file in the root directory. -->

アプリケーションがルートディレクトリに `package.json` ファイルを持つ場合のみ Heroku の Node.js のサポートが適用されます。

## Versions

<!-- You can use the `engines` section of your `package.json` to specify the version of Node.js and npm to use on Heroku. -->

Heroku 上で使用する Node.js と npm のバージョンを指定するために `package.json` の `engines` セクションを使用することができます。

	{
	  "name": "myapp",
	  "version": "0.0.1",
	  "engines": {
	    "node": "0.6.x",
	    "npm":  "1.1.x"
	  }
	}

<!-- The available versions of Node.js and npm can be found using the following: -->

Node.js と npm の利用可能なバージョンは、以下を参照して下さい。

* [Node.js version manifest](http://heroku-buildpack-nodejs.s3.amazonaws.com/manifest.nodejs)
* [npm version manifest](http://heroku-buildpack-nodejs.s3.amazonaws.com/manifest.npm)

<!-- If you do not specify a version, you will get the following defaults: -->

バージョンを指定しない場合は、デフォルトで以下のバージョンを利用します。

* Node.js: `0.4.7`
* npm: `1.0.106`

## Environment

<!-- The following environment variables will be set: -->

以下の環境変数が設定されます。

* `PATH` => `"bin:node_modules/.bin:/usr/local/bin:/usr/bin:/bin"`

## Build Behavior

<!-- The Node.js buildpack runs the following commands on your app to resolve dependencies: -->

Node.js の buildpack は、依存関係を解決するために、あなたのアプリケーションで以下のコマンドを実行します。

    $ npm install --production
    $ npm rebuild

## Runtime Behavior

<!-- The highest available version of Node.js that matches your `engines` specification will be available on the `PATH`. You can use it directly in a Procfile: -->

`engines` の指定に適合した Node.jsの利用可能な最大のバージョンは `PATH` 上で利用可能になります。よって Procfile に直接記述する事で使用することが可能です。

    web: node web.js

## Add-ons

<!-- No add-ons are provisioned by default.  If you need a SQL database for your app, add one explicitly: -->

デフォルトの状態ではアドオンは何も準備されていません。アプリケーション用にSQLデータベースが必要な場合は、明示的に追加する必要があります。

    :::term
    $ heroku addons:add shared-database
   