Herokuでは、メールサービスを提供していませんが、外部のSMTPサーバーを使用することを許可しています。
適切なemailサービスを [Heroku Add-ons](https://addons.heroku.com/)のカタログから
探し出してみて下さい。とても軽量に、設定を変更せず1日に何千通ものemailを扱うことが出来ます。

RailsからEmailを送るには
------------------------

ここでは、外部のSMTPプロバイダーを利用したemail送信のRailsアプリをセットアップする
クイックガイドを提供してみます。

### 1. deliveryメソッドの設定

`config/environment.rb`内にあるActionMailerのdeliveryメソッドをSMTPに設定

    :::ruby
    config.action_mailer.delivery_method = :smtp

### 2. SMTP接続の調整

    :::ruby
    ActionMailer::Base.smtp_settings = {
      :address  => "smtp.someserver.net",
      :port  => 25,
      :user_name  => "someone@someserver.net",
      :password  => "mypass",
      :authentication  => :login
    }

Railsがメール配信時にエラーを返すように設定したいのであれば、下記パラメータをtrueにします。

    :::ruby
    config.action_mailer.raise_delivery_errors = true
    
GmailをSMTPサーバーとして使いたいのであれば、もう少し余分な設定が必要となります。
概要は[このブログ](http://blog.heroku.com/archives/2009/11/9/tech_sending_email_with_gmail/)を参照して下さい。

### 3. Mailerクラスのビルド

Mailerクラスを作成することから始めます:

    :::term
    $ ./script/generate mailer <name>

`<name>`はクラス名（例えば、Notifier等）です。RailsのMailerは、それぞれのアクションに一つのメソッドを持ち、
`views/<class_name>`配下にテンプレートが作成されるコントローラーの動きに似ているところがあります。
Mailerでは、それぞれのメソッドが、emailメッセージの定義となります。（誰が受信者で、どんな件名で等）
emailのボディは、ビューに格納されます。

Here's an example:

    :::ruby
    class UserMailer < ActionMailer::Base
      def signup_notification(user)
        recipients "#{user.name} <#{user.email}>"
        from       "My Forum "
        subject    "Please activate your new account"
        sent_on    Time.now
        body       { :user => user, :url => activate_url(user.activation_code, :host => user.site.host }
      end
    end

And the view in `app/views/user_mailer/signup_notification.rhtml` looks like
this:

    :::html
    Your account has been created.

    Username: 
    Password: 
    Visit this url to activate your account:

<div class="callout" markdown="1">
If you're using Rails 3.0 or higher, you can call the mailer method directly, without the "deliver_" prefix.
</div>

Now you are ready to send emails. You can manually send one from the console to
make sure it’s working:

    :::term
    $ heroku console
    >>> user = User.new(:name => 'Me', :email => 'me@gmail.com', :login => 'me', :password => '1234')
    >>> UserMailer.deliver_signup_notification(user)

Check the output of `heroku logs` to confirm that the email was sent.

Once you've verified it as working, you'll probably want to hook it into your model:

    :::ruby
    after_create :deliver_signup_notification

    def deliver_signup_notification
      UserMailer.deliver_signup_notification(self)
    end
    
Sending Email with Gmail
------------------------

For limited email needs, Gmail can be a good choice.  You can send up to 500 messages a day.  The from address will ALWAYS be set to the account email address.  [This blog post](http://blog.heroku.com/archives/2009/11/9/tech_sending_email_with_gmail/) outlines the steps necessary to send email through Gmail.  Follow the instructions in the blog post, then start at step #1 above to configure Rails to use Gmail.