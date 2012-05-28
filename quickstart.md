[Heroku](http://heroku.com/how) is a polyglot cloud application platform.  With Heroku, you don't need to think about servers at all.  You can write apps in [the programming language of your choice](http://devcenter.heroku.com/articles/cedar#supported_languages_and_frameworks), back it with add-on resources such as [SQL](http://devcenter.heroku.com/articles/database) and [NoSQL](http://addons.heroku.com/mongohq) databases, [Memcached](http://addons.heroku.com/memcache), and [many others](http://addons.heroku.com/).  You manage your app using the Heroku command-line tool and you deploy code using the [Git](http://devcenter.heroku.com/articles/git) revision control system, all running on the [Heroku infrastructure.](http://heroku.com/how)

Let's get started.

## Step 1: Sign-Up 

[Sign-up](https://api.heroku.com/signup) for a Heroku account, if you don't already have one.

## Step 2: Install the Heroku Toolbelt

Install the [Heroku Toolbelt](https://toolbelt.heroku.com/) for your development operating system. 

The toolbelt contains the [Heroku client](http://devcenter.heroku.com/categories/command-line), a CLI tool for creating and managing Heroku apps; Foreman, an easy option for running your apps locally; and Git, the revision control system needed for pushing applications to Heroku.

## Step 3: Login

After installing the Toolbelt, you'll have access to the `heroku` command from your command shell.  Log in using the email address and password you used when creating your Heroku account:

    :::term
    $ heroku login
    Enter your Heroku credentials.
    Email: adam@example.com
    Password: 
    Could not find an existing public key.
    Would you like to generate one? [Yn] 
    Generating new SSH public key.
    Uploading ssh public key /Users/adam/.ssh/id_rsa.pub

Press enter at the prompt to upload your existing `ssh` key or create a new one, used for pushing code later on.

## Step 4: Deploy An Application

Choose from the following getting started tutorials to learn how to deploy your first application using a supported language or framework:

<table>
  <tr>
    <th colspan="2">Get started with...</th>
  </tr>
  <tr>
    <td style="text-align: left; width: 50%;"><a href="http://devcenter.heroku.com/articles/clojure">Clojure</a></td>
    <td style="text-align: left"><a href="http://devcenter.heroku.com/articles/facebook">Facebook</a></td>	
  </tr>
  <tr>
    <td style="text-align: left"><a href="http://devcenter.heroku.com/articles/java">Java</a>, <a href="http://devcenter.heroku.com/articles/spring-mvc-hibernate">Spring</a> or <a href="http://devcenter.heroku.com/articles/play">Play</a></td>
    <td style="text-align: left"><a href="http://devcenter.heroku.com/articles/nodejs">Node.js</a></td>
  </tr>
  <tr>
    <td style="text-align: left"><a href="http://devcenter.heroku.com/articles/python">Python</a> or <a href="http://devcenter.heroku.com/articles/django">Django</a></td>
    <td style="text-align: left"><a href="http://devcenter.heroku.com/articles/ruby">Ruby</a> or <a href="http://devcenter.heroku.com/articles/rails3">Rails</a></td>
  </tr>
  <tr>
    <td style="text-align: left"><a href="http://devcenter.heroku.com/articles/scala">Scala</a></td>
    <td></td>
  </tr>
</table>
