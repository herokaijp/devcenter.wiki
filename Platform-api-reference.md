<!--
DON'T EDIT THIS ARTICLE.
It is auto-generated, so please leave comments instead.
-->
<div class="warning">プラットフォームAPIは<a href="https://devcenter.heroku.com/articles/heroku-beta-features">ベータ版の機能</a>です。一般的に利用可能になる前には機能が変更される事があります。</div>
## 概要
プラットフォームAPIは開発者に自動化と、拡張、そして他のサービスとの統合をする力を与えます。このプラットフォームAPIを使ってプログラムからアプリを作成したり、アドオンを追加したり、以前まではダッシュボードやHerokuツールベルトにのみ関連づいていた他のタスクを実行したりすることができます。始めるための詳細については[quickstart](https://devcenter.heroku.com/articles/platform-api-quickstart)を確認してください。
### 認証
HTTPベーシック認証はメールアドレスと[APIトークン](https://devcenter.heroku.com/articles/authentication)を`{email-address}:{api-token}`という形で組み合わせ、base64でエンコードし、それぞれのリクエストの認証ヘッダに渡される必要があります。例えば  `Authorization: Basic 0123456789ABCDEF=`という形になります。
APIトークン認証は個人レベルのスクリプトではよく動きますが、サードパーティのサービスではオススメしません。私たちは、サードパーティ製のサービスへのアクセスを提供する際により精度が高く、操作性の良いものを提供するためベータでOAuthを使えるようにすることを計画しています。
### キャッシュ
全てのレスポンスは`ETag`(もしくはエンティティタグ)ヘッダを含んでおり、返されたリソースの指定されたバージョンを特定しています。この値は、繰り返しリクエストを投げて、`If-None-Match`ヘッダ内の`ETag`の値を渡す事で、リソースの変更がないかを確認するのに使う事が出来るでしょう。もしリソースに変更がなければ、空のボディと共に`304 Not Modified`ステータスが返されます。もしリソースに変更が合った場合は、リクエストは普通に処理されます。
### クライアント
クライアントは必ずHTTPSを使って`api.heroku.com`へリクエストを発行する必要があり、`Accept: application/vnd.heroku+json; version=3`というアクセプトヘッダを指定する必要があります。クライアントはトラッキングやデバッグがしやすいように、`User-Agent`ヘッダを指定しておくべきでしょう。
### cURL サンプル
実験しやすいようにcURLのサンプルが提供されています。変数は、環境変数を使って置き換えられるように、`$SOMETHING`として存在しています。サンプルは、`~/.netrc`ファイルから認証情報を取得するために、`-n`オプションを使用します。`.netrc`ファイルは以下と似たようなものを`api.heroku.com`の為に含めているべきでしょう。

```
machine api.heroku.com
  login {your-email}
  password {your-api-token}
```
### カスタムタイプ
<table>
<tr><th>名前</th><th>JSONタイプ</th><th>説明</th></tr>
<tr><td>datetime</td><td>string</td><td>iso8601フォーマットのタイムスタンプです。</td></tr>

<tr><td>uuid</td><td>string</td><td>UUIDは 8-4-4-4-12 のフォーマットです。</td></tr>
</table>
### データの完全性
ユニークIDとより人間に取って親和性の高い属性の両方は、リソースを参照するのにつかわれます。たとえば、`name`や`id`をアプリケーションを参照するのに使うでしょう。親和性の高い語彙のほうが便利かもしれませんが、`id`の方が曖昧さをさけるためにも良いでしょう。

あなたが最後にレスポンスを受信してから、リソースに変化がないかどうかを確かめるためにに、前のレスポンスから得た`Etag`の値とともに`If-Match`ヘッダを渡すでしょう。もしリソースに変更が合った場合、`412 Precondition Failed`レスポンスを受け取るはずです。もしリソースに変更がなければ、リクエストは正常に処理されます。
### エラー
失敗しているレスポンスは、適切な[status](#statuses)とJSONの内容を持ち合わせているはずです。
### エラー属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td>id</td><td>string</td><td>発生したエラーのIDです。</td><td><code>"rate_limit"</code></td></tr>

<tr><td>message</td><td>string</td><td>発生したエラーのエンドユーザ向けメッセージです。</td><td><code>"Your account reached the API limit. Please wait a few minutes before making new requests"</code></td></tr>
</table>
### エラーのレスポンス
```
HTTP/1.1 429 Too Many Requests
```
```javascript
{
  "id":       "rate_limit",
  "message":  "Your account reached the API rate limit\nPlease wait a few minutes before making new requests"
}
```
### 古いAPI
古いものを使っているものは、[legacy-api-docs.heroku.com](https://legacy-api-docs.heroku.com)を参考に、v2 APIに変えて行くべきです。
### Methods
<table>
<tr><th>メソッド</th><th>使い方</th></tr>
<tr><td>DELETE</td><td>存在しているオブジェクトを削除するのに使われます。</td></tr>

<tr><td>GET</td><td>個々のオブジェクトのリストを取得するのに使われます。</td></tr>

<tr><td>HEAD</td><td>あるオプジェクとに関するメタデータを取得するのに使われます。</td></tr>

<tr><td>PATCH</td><td>存在しているオブジェクトとの更新に使われます。</td></tr>

<tr><td>PUT</td><td>あるオブジェクトを置き換えるのに使われます。</td></tr>

<tr><td>POST</td><td>新しいオブジェクトを作成するのに使われます。</td></tr>
</table>

### メソッドの上書き
全ての[メソッド](#methods)をサポートしていないクライアントを使用している場合、`POST`と、`X-Http-Method-Override`ヘッダを使う事で、使いたいメソッドへ上書きする事ができます。例えば、`PATCH`リクエストを行うために、`X-Http-Method-Override: PATCH`ヘッダと共に`POST`を実行します。
### パラメータ
あるアクションに対して提供され得る値は、必須の値とオプションとに分けられます。予想されるタイプの値は指定されており、その中にない値が渡されいても変化しないようになっているべきです。パラメータはJSON形式になっていて、リクエストボディに渡されるべきです。
### レンジ
リストを要求するリクエストは、返って来た値のレンジを示す`Content-Range`ヘッダを返します。大きなリストは、全て取得するためには追加でリクエストが必要になるでしょう。もしリストのレスポンスが刈り込まれていた場合、`206 Partial Content`ステータと、次のレンジを示す`Next-Range`ヘッダとその値を受け取ります。次のレンジを受け取る場合は、`Range`ヘッダに前のリクエストの`Next-Range`ヘッダの内容を設定しながらリクエストを再度送ります。

`Range`APIの一般的なフォーマットは `<attribute> [<start>]..[<end>][; param1=value1, ...]`の様な形をしているでしょう。更に、`<start>`の値は、幅の開始が定義されていないことを示すために、閉じ大括弧(`]`)を接頭辞として使う事があり、同様に幅の終了が定義されていない事を示すために、開始大括弧(`[`)を`<end>`の値の接尾辞として使う事があります。

レンジ内で返される値の数は、`Range`ヘッダのパラメータリスト内の`max`キーを使う事でコントロールが可能です。例えば、始めの１０個だけの値を取得する場合、このヘッダに`Range: id ..; max=10;`と設定します。`max`は`Next-Range`を使ってイテレーションしている場合でも渡す事が出来ます。デフォルトのページサイズは200で最大サイズは1000です。

結果の並び順も`Range`ヘッダでコントロールができます。どんなリストのエンドポイントもどの属性で結果の並び替えが出来るかを示す`Accept-Ranges`ヘッダを返答します。これらのレンジの一つから、`Range`を使ったリクエストを作成して使う事ができます。例えば`GET /apps`は`Accept-Ranges: id, name`とレスポンスを返します。`name`でソートを掛けるリクエストをする場合、エンドポイントに対するリクエストに`Range: name ..`ヘッダを付与します。並び替えのデフォルトは昇順ですが、`order`パラメータで変更可能です。例えば、 `Range: name ..; order=desc`があります。
### リミット
このAPIは、不正使用やバグから守るために、それぞれのユーザが一時間当たりに投げられるリクエストの数を制限しています。それぞれのアカウントは1200トークンを保持できるリクエストトークンのプールを持っています。それぞれのAPIコールでプールから１トークンが取り除かれます。トークンはアカウントにひもづくプールに１時間に1200の割合で追加されて行き、最大は1200です。トークンが全くなくなってしまった場合、それ以降の呼び出しは、トークンが使えるようになるまで429`Too Many Requests`を返します。

現在のトークンの数を確認するために、`RateLimit-Remaining`レスポンスヘッダを使う事ができます。また、トークン数取得のため、[rate limit](#rate-limits)エンドポイントに対して問い合わせする事も出来ます。rate limit エンドポイントに対するリクエストは制限の対象としてカウントされません。もしあなたのアカウントが制限数に達したが、原因がよく分からない場合、Herokuダッシュボード上のアカウントページでAPIキーが循環していないか検討してみてください。
### リクエスト ID
それぞれのAPIのレスポンスはトラッキングがしやすいように、`Request-Id`ヘッダ内ユニークなリクエストIDを含んでいます。問題を報告する際に、この値を呈示してもらう事は、より素早く問題を特定し解決策を提供することを容易にします。
### レスポンス
APIによって返却される値は、ステータスコードの例と関係するヘッダ（一般的なHTTPのヘッダが省略された状態で）、そして(もしあれば)JSONボディの例に分けられます。
### レスポンスヘッダ
<table>
<tr><th>ヘッダ</th><th>説明</th></tr>
<tr><td>RateLimit-Remaining</td><td>この期間に許可されているリクエストの数です</td></tr>
</table>
### ステータス
<table>
<tr><th>コード</th><th>発生元</th><th>Id</th><th>メッセージ</th></tr>
<tr><td>200</td><td>両方</td><td>OK</td><td>リクエストが成功しました。</td></tr>

<tr><td>201</td><td>両方</td><td>Created</td><td>リソースが作成されました。例えば、新しいアプリケーションが作られたり、アドオンが追加された場合です。</td></tr>

<tr><td>202</td><td>両方</td><td>Accepted</td><td>リクエストが受理されましたが、処理は完了していません。</td></tr>

<tr><td>206</td><td>両方</td><td>Partial Content</td><td>リクエストは成功しましたが、これは部分的なレスポンスです。<a href='#ranges'>レンジ</a>を確認してください。</td></tr>

<tr><td>400</td><td>クライアント</td><td>Bad Request</td><td>リクエストは無効です。使用方法を確認して、再度実行してください。</td></tr>

<tr><td>401</td><td>クライアント</td><td>Unauthorized</td><td>リクエストは認証されませんでした。認証情報を確認して、再度実行してください。</td></tr>

<tr><td>402</td><td>クライアント</td><td>Payment Required</td><td>リクエストに関する支払いが完了していません。決済情報を確認した上で、再度実行してください。</td></tr>

<tr><td>403</td><td>クライアント</td><td>Forbidden</td><td>リクエストには権限が付与されていません。提供された認証情報では、指定されたリソースへのアクセスが出来ません。</td></tr>

<tr><td>404</td><td>クライアント</td><td>Not Found</td><td>リクエストが失敗しました。指定されたリクエストは存在していません。</td></tr>

<tr><td>406</td><td>クライアント</td><td>Not Acceptable</td><td>リクエストが失敗しました。<code>Accept: application/vnd.heroku+json; version=3</code> ヘッダを付与して、再度実行をしてください。</td></tr>

<tr><td>416</td><td>クライアント</td><td>Requested Range Not Satisfiable</td><td>リクエストが失敗しました。<code>Content-Range</code>ヘッダを確認して、再度実行してください。</td></tr>

<tr><td>422</td><td>クライアント</td><td>Unprocessable Entity</td><td>リクエストが失敗しました。パラメータを確認して、再度実行してください。</td></tr>

<tr><td>429</td><td>クライアント</td><td>Too Many Requests</td><td>リクエストがが失敗しました。リクエスト数の上限がリセットされるのを待って、再度実行してください。<a href='#rate-limits'>リミット</a>を確認してください。</td></tr>

<tr><td>500</td><td>Heroku</td><td>Internal Server Error</td><td>エラーが発生しました。私たちは問題について認識はしていますが、問題が続く場合は<a href='https://help.heroku.com'>サポート</a>へ連絡をください。</td></tr>

<tr><td>503</td><td>Heroku</td><td>Service Unavailable</td><td>APIは使用不可能です。さらなる詳細は、レスポンスボディを確認するか、<a href='https://status.heroku.com'>Heroku status</a>を確認してください。</td></tr>
</table>
### バージョン
APIのベータ版やリリース版はversion3で起こります。私たちはベータ版の間に作るだろう、バックの非互換性の変更についての警告や移行の方法を提供し、version3のリリース版が出たあとはバックの非互換な変更をコミットしない予定です。
### 警告
警告を伴うレスポンスは、警告について説明しているヘッダを付与しています。
### Warning Headers
<table>
<tr><th>ヘッダ</th><th>説明</th><th>例</th></tr>
<tr><td>id</td><td>警告のID</td><td><code>"stack_deprecated"</code></td></tr>

<tr><td>message</td><td>エンドユーザ向けの警告のメッセージ</td><td><code>"This stack is deprecated."</code></td></tr>
</table>
## アカウント
アカウントはHerokuでのあなたの代わりです。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>allow_tracking</strong></td><td><em>boolean</em></td><td>Google Analyticsの様なサードパーティのサービスにWebのアクティビティのトラッキングを許可させるかどうか</td><td><code>true</code></td></tr>
<tr><td><strong>beta</strong></td><td><em>boolean</em></td><td>Herokuのベータ機能を利用するかどうか</td><td><code>false</code></td></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>アカウントが作られた日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>email</strong></td><td><em>string</em></td><td>アカウントのメールアドレス</td><td><code>"username@example.com"</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>アカウントのユニークID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>last_login</strong></td><td><em>datetime</em></td><td>Herokuから最後に権限付与された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>アカウントの更新日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>verified</strong></td><td><em>boolean</em></td><td>アカウントが決済情報によって認証されたかどうか</td><td><code>false</code></td></tr>
</table>
### アカウントの情報
```
GET /account
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/account \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "allow_tracking": true,
  "beta":           false,
  "created_at":     "2012-01-01T12:00:00Z",
  "email":          "username@example.com",
  "id":             "01234567-89ab-cdef-0123-456789abcdef",
  "last_login":     "2012-01-01T12:00:00Z",
  "updated_at":     "2012-01-01T12:00:00Z",
  "verified":       false
}
```
### アカウントの更新
```
PATCH /account
```
#### オプションのパラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>allow_tracking</strong></td><td><em>boolean</em></td><td>Google Analyticsの様なサードパーティのサービスにWebのアクティビティのトラッキングを許可させるかどうか</td><td><code>true</code></td></tr>
<tr><td><strong>email</strong></td><td><em>string</em></td><td>アカウントのメールアドレス</td><td><code>"username@example.com"</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X PATCH https://api.heroku.com/account \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"allow_tracking\":true,\"email\":\"username@example.com\"}"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "allow_tracking": true,
  "beta":           false,
  "created_at":     "2012-01-01T12:00:00Z",
  "email":          "username@example.com",
  "id":             "01234567-89ab-cdef-0123-456789abcdef",
  "last_login":     "2012-01-01T12:00:00Z",
  "updated_at":     "2012-01-01T12:00:00Z",
  "verified":       false
}
```
## アカウントの機能
アカウントの機能とは、Herokuのアカウントにとって利用可能かどうかというHerokuラボの利用可能性を表しています。

### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>アカウントの機能が作られた日時</td><td><code>2012-01-01T12:00:00-00:00</code></td></tr>
<tr><td><strong>description</strong></td><td><em>string</em></td><td>アカウントの機能の説明</td><td><code>"Causes account to example."</code></td></tr>
<tr><td><strong>doc_url</strong></td><td><em>string</em></td><td>アカウントの機能のドキュメントのURL</td><td><code>"http://devcenter.heroku.com/articles/example"</code></td></tr>
<tr><td><strong>enabled</strong></td><td><em>boolean</em></td><td>アカウントの機能が有効化されたかどうか</td><td><code>true</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>アカウントの機能のユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>name</strong></td><td><em>string</em></td><td>アカウントの機能のユニークな名前</td><td><code>"example"</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>アカウントの機能が更新された日時</td><td><code>2012-01-01T12:00:00-00:00</code></td></tr>
</table>
### アカウントの機能のリスト
```
GET /account/features
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/account/features \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "created_at":  "2012-01-01T12:00:00-00:00",
    "description": "Causes account to example.",
    "doc_url":     "http://devcenter.heroku.com/articles/example",
    "enabled":     true,
    "id":          "01234567-89ab-cdef-0123-456789abcdef",
    "name":        "example",
    "updated_at":  "2012-01-01T12:00:00-00:00"
  }
]
```
### アカウントの機能の情報
```
GET /account/features/{feature_id_or_name}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/account/features/$FEATURE_ID_OR_NAME \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at":  "2012-01-01T12:00:00-00:00",
  "description": "Causes account to example.",
  "doc_url":     "http://devcenter.heroku.com/articles/example",
  "enabled":     true,
  "id":          "01234567-89ab-cdef-0123-456789abcdef",
  "name":        "example",
  "updated_at":  "2012-01-01T12:00:00-00:00"
}
```
### アカウントの機能 の更新
```
PATCH /account/features/{feature_id_or_name}
```
#### 必須パラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>enabled</strong></td><td><em>boolean</em></td><td>アカウントの機能が有効化されているかどうか</td><td><code>true</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X PATCH https://api.heroku.com/account/features/$FEATURE_ID_OR_NAME \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"enabled\":true}"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at":  "2012-01-01T12:00:00-00:00",
  "description": "Causes account to example.",
  "doc_url":     "http://devcenter.heroku.com/articles/example",
  "enabled":     true,
  "id":          "01234567-89ab-cdef-0123-456789abcdef",
  "name":        "example",
  "updated_at":  "2012-01-01T12:00:00-00:00"
}
```
## アカウントのパスワード

### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>current_password</strong></td><td><em>string</em></td><td>既存のパスワードの値</td><td><code>"0123456789abcdef"</code></td></tr>
<tr><td><strong>password</strong></td><td><em>string</em></td><td>新しいパスワードの値</td><td><code>"abcdef0123456789"</code></td></tr>
</table>
### Account Passwordの更新
```
PUT /account/password
```
#### 必須パラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>current_password</strong></td><td><em>string</em></td><td>既存のパスワードの値</td><td><code>"0123456789abcdef"</code></td></tr>
<tr><td><strong>password</strong></td><td><em>string</em></td><td>新しいパスワードの値</td><td><code>"abcdef0123456789"</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X PUT https://api.heroku.com/account/password \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"current_password\":\"0123456789abcdef\",\"password\":\"abcdef0123456789\"}"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
}
```
## アドオン
アドオンはアプリケーションに配備されているアドオンを表しています。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>config</strong></td><td><em>object</em></td><td>追加で指定されているアドオンの設定</td><td><code>{}</code></td></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>アドオンがが作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>このアドオンのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>plan:id</strong></td><td><em>uuid</em></td><td>プランに対するユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>plan:name</strong></td><td><em>string</em></td><td>プランに対するユニークな名前</td><td><code>"heroku-postgresql:dev"</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>アドオンの更新日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
</table>
### アドオンの作成
```
POST /apps/{app_id_or_name}/addons
```
#### オプションのパラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>config</strong></td><td><em>object</em></td><td>追加で指定されているアドオンの設定</td><td><code>{}</code></td></tr>
<tr><td><strong>plan:id</strong></td><td><em>uuid</em></td><td>プランに対するユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>plan:name</strong></td><td><em>string</em></td><td>プランに対するユニークな名前</td><td><code>"heroku-postgresql:dev"</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X POST https://api.heroku.com/apps/$APP_ID_OR_NAME/addons \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"config\":{},\"plan\":{\"id\":\"01234567-89ab-cdef-0123-456789abcdef\",\"name\":\"heroku-postgresql:dev\"}}"
```
#### レスポンス
```
HTTP/1.1 201の作成d
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at": "2012-01-01T12:00:00Z",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "plan": {
    "id":   "01234567-89ab-cdef-0123-456789abcdef",
    "name": "heroku-postgresql:dev"
  },
  "updated_at": "2012-01-01T12:00:00Z"
}
```
### アドオンのリスト
```
GET /apps/{app_id_or_name}/addons
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/addons \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "created_at": "2012-01-01T12:00:00Z",
    "id":         "01234567-89ab-cdef-0123-456789abcdef",
    "plan": {
      "id":   "01234567-89ab-cdef-0123-456789abcdef",
      "name": "heroku-postgresql:dev"
    },
    "updated_at": "2012-01-01T12:00:00Z"
  }
]
```
### アドオンの情報
```
GET /apps/{app_id_or_name}/addons/{addon_id}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/addons/$ADDON_ID \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at": "2012-01-01T12:00:00Z",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "plan": {
    "id":   "01234567-89ab-cdef-0123-456789abcdef",
    "name": "heroku-postgresql:dev"
  },
  "updated_at": "2012-01-01T12:00:00Z"
}
```
### アドオンの更新
```
PATCH /apps/{app_id_or_name}/addons/{addon_id}
```
#### オプションのパラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>config</strong></td><td><em>object</em></td><td>追加で指定されているアドオンの設定</td><td><code>{}</code></td></tr>
<tr><td><strong>plan:id</strong></td><td><em>uuid</em></td><td>プランに対するユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>plan:name</strong></td><td><em>string</em></td><td>プランに対するユニークな名前</td><td><code>"heroku-postgresql:dev"</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X PATCH https://api.heroku.com/apps/$APP_ID_OR_NAME/addons/$ADDON_ID \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"config\":{},\"plan\":{\"id\":\"01234567-89ab-cdef-0123-456789abcdef\",\"name\":\"heroku-postgresql:dev\"}}"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at": "2012-01-01T12:00:00Z",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "plan": {
    "id":   "01234567-89ab-cdef-0123-456789abcdef",
    "name": "heroku-postgresql:dev"
  },
  "updated_at": "2012-01-01T12:00:00Z"
}
```
### アドオンの削除
```
DELETE /apps/{app_id_or_name}/addons/{addon_id}
```
#### Curlの例
```term
$ curl -n -Xの削除 https://api.heroku.com/apps/$APP_ID_OR_NAME/addons/$ADDON_ID \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at": "2012-01-01T12:00:00Z",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "plan": {
    "id":   "01234567-89ab-cdef-0123-456789abcdef",
    "name": "heroku-postgresql:dev"
  },
  "updated_at": "2012-01-01T12:00:00Z"
}
```
## アドオンサービス
アドオンサービスはアプリケーションに配備されているだろうアドオンを表しています。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>アドオンサービスが作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>サービスのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>name</strong></td><td><em>string</em></td><td>サービスのユニークな名前</td><td><code>"heroku-postgresql"</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>アドオンサービスが更新された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
</table>
### アドオンサービスの一覧
```
GET /addon-services
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/addon-services \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "created_at": "2012-01-01T12:00:00Z",
    "id":         "01234567-89ab-cdef-0123-456789abcdef",
    "name":       "heroku-postgresql",
    "updated_at": "2012-01-01T12:00:00Z"
  }
]
```
### アドオンサービスの情報
```
GET /addon-services/{addon_service_id_or_name}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/addon-services/$ADDON_SERVICE_ID_OR_NAME \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at": "2012-01-01T12:00:00Z",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "name":       "heroku-postgresql",
  "updated_at": "2012-01-01T12:00:00Z"
}
```
## アプリケーション
アプリケーションはHeroku上でデプロイし、実行したいプログラムを表しています。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>archived_at</strong></td><td><em>datetime</em></td><td>アプリケーションがアーカイブされた日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>buildpack_provided_description</strong></td><td><em>string</em></td><td>アプリケーションのビルドパックからの説明</td><td><code>"Ruby/Rack"</code></td></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>アプリケーションが作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>git_url</strong></td><td><em>string</em></td><td>アプリケーションのGitリポジトリのURL</td><td><code>"git@heroku.com/example.git"</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>アプリケーションのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>maintenance</strong></td><td><em>boolean</em></td><td>アプリケーションのメンテナンスステータス</td><td><code>false</code></td></tr>
<tr><td><strong>name</strong></td><td><em>string</em></td><td>アプリケーションのユニークな名前</td><td><code>"example"</code></td></tr>
<tr><td><strong>owner:email</strong></td><td><em>string</em></td><td>アプリケーションの所有者のメールアドレス</td><td><code>"username@example.com"</code></td></tr>
<tr><td><strong>owner:id</strong></td><td><em>uuid</em></td><td>アプリケーションの所有者のユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>region:id</strong></td><td><em>uuid</em></td><td>アプリケーションのリージョンのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>region:name</strong></td><td><em>string</em></td><td>アプリケーションのリージョンの名前</td><td><code>"us"</code></td></tr>
<tr><td><strong>released_at</strong></td><td><em>datetime</em></td><td>アプリケーションが最後にリリースされた日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>repo_size</strong></td><td><em>number</em></td><td>アプリケーションのGitリポジトリのサイズ（バイト）</td><td><code>1024</code></td></tr>
<tr><td><strong>slug_size</strong></td><td><em>number</em></td><td>アプリケーションのスラッグの大きさ（バイト）</td><td><code>512</code></td></tr>
<tr><td><strong>stack</strong></td><td><em>string</em></td><td>アプリケーションのスタック</td><td><code>"cedar"</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>アプリケーションの更新日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>web_url</strong></td><td><em>string</em></td><td>アプリケーションのWebのURL</td><td><code>"http://example.herokuapp.com"</code></td></tr>
</table>
### アプリケーションの作成
```
POST /apps
```
#### オプションのパラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>name</strong></td><td><em>string</em></td><td>アプリケーションのユニークな名前</td><td><code>"example"</code></td></tr>
<tr><td><strong>region:id</strong></td><td><em>uuid</em></td><td>アプリケーションのリージョンのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>region:name</strong></td><td><em>string</em></td><td>アプリケーションのリージョンの名前</td><td><code>"us"</code></td></tr>
<tr><td><strong>stack</strong></td><td><em>string</em></td><td>アプリケーションのスタック</td><td><code>"cedar"</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X POST https://api.heroku.com/apps \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"name\":\"example\",\"region\":{\"id\":\"01234567-89ab-cdef-0123-456789abcdef\",\"name\":\"us\"},\"stack\":\"cedar\"}"
```
#### レスポンス
```
HTTP/1.1 201の作成d
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "archived_at":                    "2012-01-01T12:00:00Z",
  "buildpack_provided_description": "Ruby/Rack",
  "created_at":                     "2012-01-01T12:00:00Z",
  "git_url":                        "git@heroku.com/example.git",
  "id":                             "01234567-89ab-cdef-0123-456789abcdef",
  "maintenance":                    false,
  "name":                           "example",
  "owner": {
    "email": "username@example.com",
    "id":    "01234567-89ab-cdef-0123-456789abcdef"
  },
  "region": {
    "id":   "01234567-89ab-cdef-0123-456789abcdef",
    "name": "us"
  },
  "released_at":                    "2012-01-01T12:00:00Z",
  "repo_size":                      1024,
  "slug_size":                      512,
  "stack":                          "cedar",
  "updated_at":                     "2012-01-01T12:00:00Z",
  "web_url":                        "http://example.herokuapp.com"
}
```
### アプリケーションの一覧
```
GET /apps
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "archived_at":                    "2012-01-01T12:00:00Z",
    "buildpack_provided_description": "Ruby/Rack",
    "created_at":                     "2012-01-01T12:00:00Z",
    "git_url":                        "git@heroku.com/example.git",
    "id":                             "01234567-89ab-cdef-0123-456789abcdef",
    "maintenance":                    false,
    "name":                           "example",
    "owner": {
      "email": "username@example.com",
      "id":    "01234567-89ab-cdef-0123-456789abcdef"
    },
    "region": {
      "id":   "01234567-89ab-cdef-0123-456789abcdef",
      "name": "us"
    },
    "released_at":                    "2012-01-01T12:00:00Z",
    "repo_size":                      1024,
    "slug_size":                      512,
    "stack":                          "cedar",
    "updated_at":                     "2012-01-01T12:00:00Z",
    "web_url":                        "http://example.herokuapp.com"
  }
]
```
### アプリケーションの情報
```
GET /apps/{app_id_or_name}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "archived_at":                    "2012-01-01T12:00:00Z",
  "buildpack_provided_description": "Ruby/Rack",
  "created_at":                     "2012-01-01T12:00:00Z",
  "git_url":                        "git@heroku.com/example.git",
  "id":                             "01234567-89ab-cdef-0123-456789abcdef",
  "maintenance":                    false,
  "name":                           "example",
  "owner": {
    "email": "username@example.com",
    "id":    "01234567-89ab-cdef-0123-456789abcdef"
  },
  "region": {
    "id":   "01234567-89ab-cdef-0123-456789abcdef",
    "name": "us"
  },
  "released_at":                    "2012-01-01T12:00:00Z",
  "repo_size":                      1024,
  "slug_size":                      512,
  "stack":                          "cedar",
  "updated_at":                     "2012-01-01T12:00:00Z",
  "web_url":                        "http://example.herokuapp.com"
}
```
### アプリケーションの更新
```
PATCH /apps/{app_id_or_name}
```
#### オプションのパラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>maintenance</strong></td><td><em>boolean</em></td><td>maintenance status of app</td><td><code>false</code></td></tr>
<tr><td><strong>name</strong></td><td><em>string</em></td><td>unique name of app</td><td><code>"example"</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X PATCH https://api.heroku.com/apps/$APP_ID_OR_NAME \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"maintenance\":false,\"name\":\"example\"}"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "archived_at":                    "2012-01-01T12:00:00Z",
  "buildpack_provided_description": "Ruby/Rack",
  "created_at":                     "2012-01-01T12:00:00Z",
  "git_url":                        "git@heroku.com/example.git",
  "id":                             "01234567-89ab-cdef-0123-456789abcdef",
  "maintenance":                    false,
  "name":                           "example",
  "owner": {
    "email": "username@example.com",
    "id":    "01234567-89ab-cdef-0123-456789abcdef"
  },
  "region": {
    "id":   "01234567-89ab-cdef-0123-456789abcdef",
    "name": "us"
  },
  "released_at":                    "2012-01-01T12:00:00Z",
  "repo_size":                      1024,
  "slug_size":                      512,
  "stack":                          "cedar",
  "updated_at":                     "2012-01-01T12:00:00Z",
  "web_url":                        "http://example.herokuapp.com"
}
```
### アプリケーションの削除
```
DELETE /apps/{app_id_or_name}
```
#### Curlの例
```term
$ curl -n -Xの削除 https://api.heroku.com/apps/$APP_ID_OR_NAME \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "archived_at":                    "2012-01-01T12:00:00Z",
  "buildpack_provided_description": "Ruby/Rack",
  "created_at":                     "2012-01-01T12:00:00Z",
  "git_url":                        "git@heroku.com/example.git",
  "id":                             "01234567-89ab-cdef-0123-456789abcdef",
  "maintenance":                    false,
  "name":                           "example",
  "owner": {
    "email": "username@example.com",
    "id":    "01234567-89ab-cdef-0123-456789abcdef"
  },
  "region": {
    "id":   "01234567-89ab-cdef-0123-456789abcdef",
    "name": "us"
  },
  "released_at":                    "2012-01-01T12:00:00Z",
  "repo_size":                      1024,
  "slug_size":                      512,
  "stack":                          "cedar",
  "updated_at":                     "2012-01-01T12:00:00Z",
  "web_url":                        "http://example.herokuapp.com"
}
```
## アプリケーションの機能
アプリケーションの機能とは、Herokuのアプリケーションにとって利用可能かどうかというHerokuラボの利用可能性を表しています。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>アプリケーションの機能が作成された日時</td><td><code>2012-01-01T12:00:00-00:00</code></td></tr>
<tr><td><strong>description</strong></td><td><em>string</em></td><td>アプリケーションの機能の説明</td><td><code>"Causes app to example."</code></td></tr>
<tr><td><strong>doc_url</strong></td><td><em>string</em></td><td>アプリケーションの機能のドキュメントのURL</td><td><code>"http://devcenter.heroku.com/articles/example"</code></td></tr>
<tr><td><strong>enabled</strong></td><td><em>boolean</em></td><td>アプリケーションの機能が利用可能かどうか</td><td><code>true</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>アプリケーションの機能のユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>name</strong></td><td><em>string</em></td><td>uアプリケーションの機能のユニークな名前</td><td><code>"example"</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>アプリケーションの機能が更新された日時</td><td><code>2012-01-01T12:00:00-00:00</code></td></tr>
</table>
### アプリケーションの機能の一覧
```
GET /apps/{app_id_or_name}/features
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/features \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "created_at":  "2012-01-01T12:00:00-00:00",
    "description": "Causes app to example.",
    "doc_url":     "http://devcenter.heroku.com/articles/example",
    "enabled":     true,
    "id":          "01234567-89ab-cdef-0123-456789abcdef",
    "name":        "example",
    "updated_at":  "2012-01-01T12:00:00-00:00"
  }
]
```
### アプリケーションの機能の情報
```
GET /apps/{app_id_or_name}/features/{feature_id_or_name}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/features/$FEATURE_ID_OR_NAME \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at":  "2012-01-01T12:00:00-00:00",
  "description": "Causes app to example.",
  "doc_url":     "http://devcenter.heroku.com/articles/example",
  "enabled":     true,
  "id":          "01234567-89ab-cdef-0123-456789abcdef",
  "name":        "example",
  "updated_at":  "2012-01-01T12:00:00-00:00"
}
```
### アプリケーションの機能の更新
```
PATCH /apps/{app_id_or_name}/features/{feature_id_or_name}
```
#### 必須パラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>enabled</strong></td><td><em>boolean</em></td><td>アプリケーションの機能が利用可能かどうか</td><td><code>true</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X PATCH https://api.heroku.com/apps/$APP_ID_OR_NAME/features/$FEATURE_ID_OR_NAME \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"enabled\":true}"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at":  "2012-01-01T12:00:00-00:00",
  "description": "Causes app to example.",
  "doc_url":     "http://devcenter.heroku.com/articles/example",
  "enabled":     true,
  "id":          "01234567-89ab-cdef-0123-456789abcdef",
  "name":        "example",
  "updated_at":  "2012-01-01T12:00:00-00:00"
}
```
## アプリケーショントランスファー
[トランスファー](https://devcenter.heroku.com/articles/transferring-apps)はユーザにアプリケーションの所有権を他のユーザに移す事を許します。移行されたアプリケーションは無料か有料のリソースを持っていると思いますが、もし有料ならば、受け取ったユーザは[アカウントの認証](https://devcenter.heroku.com/articles/account-verification)をする必要があります。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>トランスファーが作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>app:id</strong></td><td><em>string</em></td><td>移行されたアプリケーションのユニークなID</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
<tr><td><strong>app:name</strong></td><td><em>string</em></td><td>移行されたアプリケーションの名前</td><td><code>"example"</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>このトランスファーのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>owner:id</strong></td><td><em>string</em></td><td>送信したユーザのユニークなID</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
<tr><td><strong>owner:email</strong></td><td><em>string</em></td><td>送信したユーザのメールアドレス</td><td><code>"username@example.com"</code></td></tr>
<tr><td><strong>recipient:id</strong></td><td><em>string</em></td><td>受信するユーザのユニークなID</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
<tr><td><strong>recipient:email</strong></td><td><em>string</em></td><td>受信するユーザのメールアドレス</td><td><code>"username@example.com"</code></td></tr>
<tr><td><strong>state</strong></td><td><em>string</em></td><td>トランスファーの最新の状態; accepted/declined/pending</td><td><code>"pending"</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>トランスファーが更新された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
</table>
### アプリケーショントランスファーの作成
```
POST /account/app-transfers
```
#### オプションのパラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>app:id</strong></td><td><em>string</em></td><td>移行されたアプリケーションのユニークなID</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
<tr><td><strong>app:name</strong></td><td><em>string</em></td><td>移行されたアプリケーションの名前</td><td><code>"example"</code></td></tr>
<tr><td><strong>recipient:id</strong></td><td><em>string</em></td><td>受信するユーザのユニークなID</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
<tr><td><strong>recipient:email</strong></td><td><em>string</em></td><td>受信するユーザのメールアドレス</td><td><code>"username@example.com"</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X POST https://api.heroku.com/account/app-transfers \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"app\":{\"id\":\"01234567-89ab-cdef-0123-456789abcdef\",\"name\":\"example\"},\"recipient\":{\"email\":\"username@example.com\",\"id\":\"01234567-89ab-cdef-0123-456789abcdef\"}}"
```
#### レスポンス
```
HTTP/1.1 201の作成d
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at": "2012-01-01T12:00:00Z",
  "app": {
    "id":   "01234567-89ab-cdef-0123-456789abcdef",
    "name": "example"
  },
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "owner": {
    "id":    "01234567-89ab-cdef-0123-456789abcdef",
    "email": "username@example.com"
  },
  "recipient": {
    "id":    "01234567-89ab-cdef-0123-456789abcdef",
    "email": "username@example.com"
  },
  "state":      "pending",
  "updated_at": "2012-01-01T12:00:00Z"
}
```
### アプリケーショントランスファーの一覧
```
GET /account/app-transfers
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/account/app-transfers \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "created_at": "2012-01-01T12:00:00Z",
    "app": {
      "id":   "01234567-89ab-cdef-0123-456789abcdef",
      "name": "example"
    },
    "id":         "01234567-89ab-cdef-0123-456789abcdef",
    "owner": {
      "id":    "01234567-89ab-cdef-0123-456789abcdef",
      "email": "username@example.com"
    },
    "recipient": {
      "id":    "01234567-89ab-cdef-0123-456789abcdef",
      "email": "username@example.com"
    },
    "state":      "pending",
    "updated_at": "2012-01-01T12:00:00Z"
  }
]
```
### アプリケーショントランスファーの情報
```
GET /account/app-transfers/{transfer_id}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/account/app-transfers/$TRANSFER_ID \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at": "2012-01-01T12:00:00Z",
  "app": {
    "id":   "01234567-89ab-cdef-0123-456789abcdef",
    "name": "example"
  },
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "owner": {
    "id":    "01234567-89ab-cdef-0123-456789abcdef",
    "email": "username@example.com"
  },
  "recipient": {
    "id":    "01234567-89ab-cdef-0123-456789abcdef",
    "email": "username@example.com"
  },
  "state":      "pending",
  "updated_at": "2012-01-01T12:00:00Z"
}
```
### アプリケーショントランスファーの更新
```
PATCH /account/app-transfers/{transfer_id}
```
#### 必須パラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>state</strong></td><td><em>string</em></td><td>トランスファーの最新の状態; accepted/declined/pending</td><td><code>"pending"</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X PATCH https://api.heroku.com/account/app-transfers/$TRANSFER_ID \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"state\":\"pending\"}"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at": "2012-01-01T12:00:00Z",
  "app": {
    "id":   "01234567-89ab-cdef-0123-456789abcdef",
    "name": "example"
  },
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "owner": {
    "id":    "01234567-89ab-cdef-0123-456789abcdef",
    "email": "username@example.com"
  },
  "recipient": {
    "id":    "01234567-89ab-cdef-0123-456789abcdef",
    "email": "username@example.com"
  },
  "state":      "pending",
  "updated_at": "2012-01-01T12:00:00Z"
}
```
### アプリケーショントランスファーの削除
```
DELETE /account/app-transfers/{transfer_id}
```
#### Curlの例
```term
$ curl -n -X Delete https://api.heroku.com/account/app-transfers/$TRANSFER_ID \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at": "2012-01-01T12:00:00Z",
  "app": {
    "id":   "01234567-89ab-cdef-0123-456789abcdef",
    "name": "example"
  },
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "owner": {
    "id":    "01234567-89ab-cdef-0123-456789abcdef",
    "email": "username@example.com"
  },
  "recipient": {
    "id":    "01234567-89ab-cdef-0123-456789abcdef",
    "email": "username@example.com"
  },
  "state":      "pending",
  "updated_at": "2012-01-01T12:00:00Z"
}
```
## コラボレータ
コラボレータはHerokuのアプリケーションにアクセスできるようになった他のユーザです。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>コラボレータが作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>このコラボレータのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>silent</strong></td><td><em>boolean</em></td><td>trueの場合、コラボレーション用の招待をメールで送るのをやめます</td><td><code>false</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>コラボレータが更新された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>user:email</strong></td><td><em>string</em></td><td>コラボレータのメールアドレス</td><td><code>"collaborator@example.com"</code></td></tr>
<tr><td><strong>user:id</strong></td><td><em>uuid</em></td><td>ユーザのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
</table>
### コラボレータの作成
```
POST /apps/{app_id_or_name}/collaborators
```
#### オプションのパラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>silent</strong></td><td><em>boolean</em></td><td>trueの場合、コラボレーション用の招待をメールで送るのをやめます</td><td><code>false</code></td></tr>
<tr><td><strong>user:email</strong></td><td><em>string</em></td><td>コラボレータのメールアドレス</td><td><code>"collaborator@example.com"</code></td></tr>
<tr><td><strong>user:id</strong></td><td><em>uuid</em></td><td>ユーザのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X POST https://api.heroku.com/apps/$APP_ID_OR_NAME/collaborators \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"silent\":false,\"user\":{\"email\":\"collaborator@example.com\",\"id\":\"01234567-89ab-cdef-0123-456789abcdef\"}}"
```
#### レスポンス
```
HTTP/1.1 201の作成d
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at": "2012-01-01T12:00:00Z",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "updated_at": "2012-01-01T12:00:00Z",
  "user": {
    "email": "collaborator@example.com",
    "id":    "01234567-89ab-cdef-0123-456789abcdef"
  }
}
```
### コラボレータの一覧
```
GET /apps/{app_id_or_name}/collaborators
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/collaborators \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "created_at": "2012-01-01T12:00:00Z",
    "id":         "01234567-89ab-cdef-0123-456789abcdef",
    "updated_at": "2012-01-01T12:00:00Z",
    "user": {
      "email": "collaborator@example.com",
      "id":    "01234567-89ab-cdef-0123-456789abcdef"
    }
  }
]
```
### コラボレータの情報
```
GET /apps/{app_id_or_name}/collaborators/{collaborator_id_or_email}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/collaborators/$COLLABORATOR_ID_OR_EMAIL \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at": "2012-01-01T12:00:00Z",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "updated_at": "2012-01-01T12:00:00Z",
  "user": {
    "email": "collaborator@example.com",
    "id":    "01234567-89ab-cdef-0123-456789abcdef"
  }
}
```
### コラボレータの削除
```
DELETE /apps/{app_id_or_name}/collaborators/{collaborator_id_or_email}
```
#### Curlの例
```term
$ curl -n -X Delete https://api.heroku.com/apps/$APP_ID_OR_NAME/collaborators/$COLLABORATOR_ID_OR_EMAIL \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at": "2012-01-01T12:00:00Z",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "updated_at": "2012-01-01T12:00:00Z",
  "user": {
    "email": "collaborator@example.com",
    "id":    "01234567-89ab-cdef-0123-456789abcdef"
  }
}
```
## 設定変数
設定変数はHerokuのアプリケーションへ提供される設定情報の管理を許可します。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>{key}</strong></td><td><em>string</em></td><td>Dynoの環境用のキーバリューのペア</td><td><code>"{value}"</code></td></tr>
</table>
### 設定変数の情報
```
GET /apps/{app_id_or_name}/config-vars
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/config-vars \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "FOO":  "bar",
  "BAZ":  "qux",
  "QUUX": "corge"
}
```
### 設定変数の更新
```
PATCH /apps/{app_id_or_name}/config-vars
```
#### Curlの例
```term
$ curl -n -X PATCH https://api.heroku.com/apps/$APP_ID_OR_NAME/config-vars \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{}"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "BAZ":  "grault",
  "QUUX": "corge"
}
```
## ドメイン
ドメインは、Herokuのアプリケーションへどのルータが接続されるべきかを定義します。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>ドメインが作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>hostname</strong></td><td><em>string</em></td><td>完全なホスト名</td><td><code>"subdomain.example.com"</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>このドメインのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>ドメインが更新された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
</table>
### ドメインの作成
```
POST /apps/{app_id_or_name}/domains
```
#### 必須パラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>hostname</strong></td><td><em>string</em></td><td>完全なホスト名</td><td><code>"subdomain.example.com"</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X POST https://api.heroku.com/apps/$APP_ID_OR_NAME/domains \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"hostname\":\"subdomain.example.com\"}"
```
#### レスポンス
```
HTTP/1.1 201の作成d
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at": "2012-01-01T12:00:00Z",
  "hostname":   "subdomain.example.com",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "updated_at": "2012-01-01T12:00:00Z"
}
```
### ドメインの一覧
```
GET /apps/{app_id_or_name}/domains
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/domains \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "created_at": "2012-01-01T12:00:00Z",
    "hostname":   "subdomain.example.com",
    "id":         "01234567-89ab-cdef-0123-456789abcdef",
    "updated_at": "2012-01-01T12:00:00Z"
  }
]
```
### ドメインの情報
```
GET /apps/{app_id_or_name}/domains/{domain_id_or_hostname}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/domains/$DOMAIN_ID_OR_HOSTNAME \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at": "2012-01-01T12:00:00Z",
  "hostname":   "subdomain.example.com",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "updated_at": "2012-01-01T12:00:00Z"
}
```
### Domainの削除
```
DELETE /apps/{app_id_or_name}/domains/{domain_id_or_hostname}
```
#### Curlの例
```term
$ curl -n -X Delete https://api.heroku.com/apps/$APP_ID_OR_NAME/domains/$DOMAIN_ID_OR_HOSTNAME \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at": "2012-01-01T12:00:00Z",
  "hostname":   "subdomain.example.com",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "updated_at": "2012-01-01T12:00:00Z"
}
```
## Dyno
DynoはHerokuのアプリケーションの実行処理をカプセル化します。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>attach</strong></td><td><em>boolean</em></td><td>出力を流しているかどうか</td><td><code>true</code></td></tr>
<tr><td><strong>attach_url</strong></td><td><em>string</em></td><td>付属したプロセスから出力を流しているURLか、プロセスがひもづいていない場合はnullが入ります</td><td><code>"rendezvous://rendezvous.runtime.heroku.com:5000/{rendezvous-id}"</code></td></tr>
<tr><td><strong>command</strong></td><td><em>string</em></td><td>このプロセスを開始するために使われるコマンド</td><td><code>"bash"</code></td></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>ドメインが作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>env</strong></td><td><em>hash</em></td><td>Dynoの実行のための追加の環境変数</td><td><code>{"COLUMNS"=>80, "LINES"=>24}</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>このDynoのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>name</strong></td><td><em>string</em></td><td>アプリ上でのこのプロセスの名前</td><td><code>"run.1"</code></td></tr>
<tr><td><strong>release:id</strong></td><td><em>uuid</em></td><td>このプロセスが開始されたリリースのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>release:version</strong></td><td><em>number</em></td><td>このプロセスが開始されたリリースのユニークなバージョン</td><td><code>456</code></td></tr>
<tr><td><strong>size</strong></td><td><em>number</em></td><td>Dynoのサイズ (デフォルトは1)</td><td><code>1</code></td></tr>
<tr><td><strong>state</strong></td><td><em>string</em></td><td>プロセスの現在のステータス(以下のどれか: crashed, down, idle, starting, up)</td><td><code>"up"</code></td></tr>
<tr><td><strong>type</strong></td><td><em>string</em></td><td>プロセスのタイプ</td><td><code>"run"</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>プロセスが最後に状態を変えた日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
</table>
### Dynoの作成
```
POST /apps/{app_id_or_name}/dynos
```
#### 必須パラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>command</strong></td><td><em>string</em></td><td>このプロセスを開始するために使われるコマンド</td><td><code>"bash"</code></td></tr>
</table>
#### オプションのパラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>attach</strong></td><td><em>boolean</em></td><td>出力を流しているかどうか</td><td><code>true</code></td></tr>
<tr><td><strong>env</strong></td><td><em>hash</em></td><td>Dynoの実行のための追加の環境変数</td><td><code>{"COLUMNS"=>80, "LINES"=>24}</code></td></tr>
<tr><td><strong>size</strong></td><td><em>number</em></td><td>Dynoのサイズ (デフォルトは1)</td><td><code>1</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X POST https://api.heroku.com/apps/$APP_ID_OR_NAME/dynos \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"attach\":true,\"env\":{\"COLUMNS\":80,\"LINES\":24},\"size\":1,\"command\":\"bash\"}"
```
#### レスポンス
```
HTTP/1.1 201 Created
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "attach_url": "rendezvous://rendezvous.runtime.heroku.com:5000/{rendezvous-id}",
  "command":    "bash",
  "created_at": "2012-01-01T12:00:00Z",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "name":       "run.1",
  "release": {
    "id":      "01234567-89ab-cdef-0123-456789abcdef",
    "version": 456
  },
  "size":       1,
  "state":      "up",
  "type":       "run",
  "updated_at": "2012-01-01T12:00:00Z"
}
```
### Dynoの一覧
```
GET /apps/{app_id_or_name}/dynos
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/dynos \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "attach_url": "rendezvous://rendezvous.runtime.heroku.com:5000/{rendezvous-id}",
    "command":    "bash",
    "created_at": "2012-01-01T12:00:00Z",
    "id":         "01234567-89ab-cdef-0123-456789abcdef",
    "name":       "run.1",
    "release": {
      "id":      "01234567-89ab-cdef-0123-456789abcdef",
      "version": 456
    },
    "size":       1,
    "state":      "up",
    "type":       "run",
    "updated_at": "2012-01-01T12:00:00Z"
  }
]
```
### Dynoの情報
```
GET /apps/{app_id_or_name}/dynos/{dyno_id_or_name}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/dynos/$DYNO_ID_OR_NAME \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "attach_url": "rendezvous://rendezvous.runtime.heroku.com:5000/{rendezvous-id}",
  "command":    "bash",
  "created_at": "2012-01-01T12:00:00Z",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "name":       "run.1",
  "release": {
    "id":      "01234567-89ab-cdef-0123-456789abcdef",
    "version": 456
  },
  "size":       1,
  "state":      "up",
  "type":       "run",
  "updated_at": "2012-01-01T12:00:00Z"
}
```
### Dynoの削除
```
DELETE /apps/{app_id_or_name}/dynos/{dyno_id_or_name}
```
#### Curlの例
```term
$ curl -n -X Delete https://api.heroku.com/apps/$APP_ID_OR_NAME/dynos/$DYNO_ID_OR_NAME \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "attach_url": "rendezvous://rendezvous.runtime.heroku.com:5000/{rendezvous-id}",
  "command":    "bash",
  "created_at": "2012-01-01T12:00:00Z",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "name":       "run.1",
  "release": {
    "id":      "01234567-89ab-cdef-0123-456789abcdef",
    "version": 456
  },
  "size":       1,
  "state":      "up",
  "type":       "run",
  "updated_at": "2012-01-01T12:00:00Z"
}
```
## 構成
あなたのアプリケーションのために維持されるべきプロセスの構成です。コマンドとタイプは、アプリケーションと共にアップロードされたProcfileによって定義されます。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>command</strong></td><td><em>string</em></td><td>プロセスタイプの為に使うコマンド</td><td><code>"bundle exec rails server -p $PORT"</code></td></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>プロセスタイプが作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>このプロセスタイプのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>quantity</strong></td><td><em>number</em></td><td>維持しているプロセスの数</td><td><code>1</code></td></tr>
<tr><td><strong>size</strong></td><td><em>number</em></td><td>Dynoの数 (デフォルトは1)</td><td><code>1</code></td></tr>
<tr><td><strong>type</strong></td><td><em>string</em></td><td>維持しているプロセスのタイプ</td><td><code>"web"</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>Dynoのタイプが更新された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
</table>
### 構成の一覧
```
GET /apps/{app_id_or_name}/formation
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/formation \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "command":    "bundle exec rails server -p $PORT",
    "created_at": "2012-01-01T12:00:00Z",
    "id":         "01234567-89ab-cdef-0123-456789abcdef",
    "quantity":   1,
    "size":       1,
    "type":       "web",
    "updated_at": "2012-01-01T12:00:00Z"
  }
]
```
### 構成の情報
```
GET /apps/{app_id_or_name}/formation/{formation_id_or_type}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/formation/$FORMATION_ID_OR_TYPE \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "command":    "bundle exec rails server -p $PORT",
  "created_at": "2012-01-01T12:00:00Z",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "quantity":   1,
  "size":       1,
  "type":       "web",
  "updated_at": "2012-01-01T12:00:00Z"
}
```
### 構成の更新
```
PATCH /apps/{app_id_or_name}/formation/{formation_id_or_type}
```
#### オプションのパラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>quantity</strong></td><td><em>number</em></td><td>number of processes to maintain</td><td><code>1</code></td></tr>
<tr><td><strong>size</strong></td><td><em>number</em></td><td>dyno size (default: 1)</td><td><code>1</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X PATCH https://api.heroku.com/apps/$APP_ID_OR_NAME/formation/$FORMATION_ID_OR_TYPE \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"quantity\":1,\"size\":1}"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "command":    "bundle exec rails server -p $PORT",
  "created_at": "2012-01-01T12:00:00Z",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "quantity":   1,
  "size":       1,
  "type":       "web",
  "updated_at": "2012-01-01T12:00:00Z"
}
```
## キー
キーはアカウントに関連づいており、Gitのオペレーションが出来るようにユーザに権限付与するために使われる公開SSHキーを表しています。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>キーが作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>email</strong></td><td><em>string</em></td><td>キーの内容で提供されているメールアドレス</td><td><code>"username@example.com"</code></td></tr>
<tr><td><strong>fingerprint</strong></td><td><em>string</em></td><td>内容を元にしているユニークな文字列</td><td><code>"17:63:a4:ba:24:d3:7f:af:17:c8:94:82:7e:80:56:bf"</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>このキーのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>public_key</strong></td><td><em>string</em></td><td>アップロードされた、完全なpublic_key</td><td><code>"ssh-rsa AAAAB3NzaC1ycVc/../839Uv username@example.com"</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>キーが更新された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
</table>
### キーの作成
```
POST /account/keys
```
#### 必須パラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>public_key</strong></td><td><em>string</em></td><td>アップロードされた、完全なpublic_key</td><td><code>"ssh-rsa AAAAB3NzaC1ycVc/../839Uv username@example.com"</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X POST https://api.heroku.com/account/keys \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"public_key\":\"ssh-rsa AAAAB3NzaC1ycVc/../839Uv username@example.com\"}"
```
#### レスポンス
```
HTTP/1.1 201 Created
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at":  "2012-01-01T12:00:00Z",
  "email":       "username@example.com",
  "fingerprint": "17:63:a4:ba:24:d3:7f:af:17:c8:94:82:7e:80:56:bf",
  "id":          "01234567-89ab-cdef-0123-456789abcdef",
  "public_key":  "ssh-rsa AAAAB3NzaC1ycVc/../839Uv username@example.com",
  "updated_at":  "2012-01-01T12:00:00Z"
}
```
### キーの一覧
```
GET /account/keys
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/account/keys \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "created_at":  "2012-01-01T12:00:00Z",
    "email":       "username@example.com",
    "fingerprint": "17:63:a4:ba:24:d3:7f:af:17:c8:94:82:7e:80:56:bf",
    "id":          "01234567-89ab-cdef-0123-456789abcdef",
    "public_key":  "ssh-rsa AAAAB3NzaC1ycVc/../839Uv username@example.com",
    "updated_at":  "2012-01-01T12:00:00Z"
  }
]
```
### キーの情報
```
GET /account/keys/{key_id_or_fingerprint}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/account/keys/$KEY_ID_OR_FINGERPRINT \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at":  "2012-01-01T12:00:00Z",
  "email":       "username@example.com",
  "fingerprint": "17:63:a4:ba:24:d3:7f:af:17:c8:94:82:7e:80:56:bf",
  "id":          "01234567-89ab-cdef-0123-456789abcdef",
  "public_key":  "ssh-rsa AAAAB3NzaC1ycVc/../839Uv username@example.com",
  "updated_at":  "2012-01-01T12:00:00Z"
}
```
### キーの削除
```
DELETE /account/keys/{key_id_or_fingerprint}
```
#### Curlの例
```term
$ curl -n -Xの削除 https://api.heroku.com/account/keys/$KEY_ID_OR_FINGERPRINT \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at":  "2012-01-01T12:00:00Z",
  "email":       "username@example.com",
  "fingerprint": "17:63:a4:ba:24:d3:7f:af:17:c8:94:82:7e:80:56:bf",
  "id":          "01234567-89ab-cdef-0123-456789abcdef",
  "public_key":  "ssh-rsa AAAAB3NzaC1ycVc/../839Uv username@example.com",
  "updated_at":  "2012-01-01T12:00:00Z"
}
```
## ログドレイン
[ログドレイン](https://devcenter.heroku.com/articles/logging#syslog-drains)はHerokuのログを外部的なシステムログサーバへ長期的にアーカイブできるような方法を提供しています。 この外部サービスはHerokuからシステムログのパケットを受け取るように設定されている必要があります。さらに、そのURLはこのAPIヲ使ってアプリケーションに追加することが可能です。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>addon:id</strong></td><td><em>uuid</em></td><td>ドレインを提供するアドオンのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>ログドレインが作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>このログドレインのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>ログセッションが更新された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>url</strong></td><td><em>string</em></td><td>ログドレインと関連づいているURL</td><td><code>"https://example.com/drain"</code></td></tr>
</table>
### ログドレインの作成
```
POST /apps/{app_id_or_name}/log-drains
```
#### 必須パラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>url</strong></td><td><em>string</em></td><td>ログドレインと関連づいているURL</td><td><code>"https://example.com/drain"</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X POST https://api.heroku.com/apps/$APP_ID_OR_NAME/log-drains \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"url\":\"https://example.com/drain\"}"
```
#### レスポンス
```
HTTP/1.1 201の作成d
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "addon": {
    "id": "01234567-89ab-cdef-0123-456789abcdef"
  },
  "created_at": "2012-01-01T12:00:00Z",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "updated_at": "2012-01-01T12:00:00Z",
  "url":        "https://example.com/drain"
}
```
### ログドレインの一覧
```
GET /apps/{app_id_or_name}/log-drains
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/log-drains \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "addon": {
      "id": "01234567-89ab-cdef-0123-456789abcdef"
    },
    "created_at": "2012-01-01T12:00:00Z",
    "id":         "01234567-89ab-cdef-0123-456789abcdef",
    "updated_at": "2012-01-01T12:00:00Z",
    "url":        "https://example.com/drain"
  }
]
```
### ログドレインの情報
```
GET /apps/{app_id_or_name}/log-drains/{drain_id_or_url}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/log-drains/$DRAIN_ID_OR_URL \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "addon": {
    "id": "01234567-89ab-cdef-0123-456789abcdef"
  },
  "created_at": "2012-01-01T12:00:00Z",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "updated_at": "2012-01-01T12:00:00Z",
  "url":        "https://example.com/drain"
}
```
### ログドレインの削除
```
DELETE /apps/{app_id_or_name}/log-drains/{drain_id_or_url}
```
#### Curlの例
```term
$ curl -n -Xの削除 https://api.heroku.com/apps/$APP_ID_OR_NAME/log-drains/$DRAIN_ID_OR_URL \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "addon": {
    "id": "01234567-89ab-cdef-0123-456789abcdef"
  },
  "created_at": "2012-01-01T12:00:00Z",
  "id":         "01234567-89ab-cdef-0123-456789abcdef",
  "updated_at": "2012-01-01T12:00:00Z",
  "url":        "https://example.com/drain"
}
```
## ログセッション
ログセッションはあなたのアプリケーションのログからデータを流すURLを提供します。出力は、提供されているLogplexのURLへHTTP GETメソッドを実行し、そのあと繰り返しそのソケットから読み取る事で実行されます。セッションは作成されてから５分間か接続が成功してから１時間までは利用可能です。アプリケーションのログへの継続的なアクセスのために、[ログドレイン](https://devcenter.heroku.com/articles/logging#syslog-drains)の設定をしたほうが良いでしょう。
Log sessions provide a URL to stream data from your app logs. Streaming is performed by doing an HTTP GET method on the provided Logplex URL and then repeatedly reading from the socket. Sessions remain available for about 5 minutes after creation or about one hour after connecting. For continuous access to an app's log, you should set up a [log drain](https://devcenter.heroku.com/articles/logging#syslog-drains).
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>ログの接続が作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>dyno</strong></td><td><em>string</em></td><td>結果を制限するためのDynoの指定</td><td><code>"web.1"</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>このログセッションのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>lines</strong></td><td><em>number</em></td><td>一度に流すログの行数</td><td><code>10</code></td></tr>
<tr><td><strong>logplex_url</strong></td><td><em>string</em></td><td>ログを流すためのセッションのURL</td><td><code>"https://logplex.heroku.com/sessions/01234567-89ab-cdef-0123-456789abcdef?srv=1325419200"</code></td></tr>
<tr><td><strong>source</strong></td><td><em>string</em></td><td>結果を制限するためのログのソースの指定</td><td><code>"app"</code></td></tr>
<tr><td><strong>tail</strong></td><td><em>boolean</em></td><td>実行中のログを流すかどうか</td><td><code>true</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>ログのセッションが更新された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
</table>
### ログセッションの作成
```
POST /apps/{app_id_or_name}/log-sessions
```
#### オプションのパラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>dyno</strong></td><td><em>string</em></td><td>dyno to limit results to</td><td><code>"web.1"</code></td></tr>
<tr><td><strong>lines</strong></td><td><em>number</em></td><td>number of log lines to stream at once</td><td><code>10</code></td></tr>
<tr><td><strong>source</strong></td><td><em>string</em></td><td>log source to limit results to</td><td><code>"app"</code></td></tr>
<tr><td><strong>tail</strong></td><td><em>boolean</em></td><td>whether to stream ongoing logs</td><td><code>true</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X POST https://api.heroku.com/apps/$APP_ID_OR_NAME/log-sessions \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"dyno\":\"web.1\",\"lines\":10,\"source\":\"app\",\"tail\":true}"
```
#### レスポンス
```
HTTP/1.1 201 Created
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at":  "2012-01-01T12:00:00Z",
  "id":          "01234567-89ab-cdef-0123-456789abcdef",
  "logplex_url": "https://logplex.heroku.com/sessions/01234567-89ab-cdef-0123-456789abcdef?srv=1325419200",
  "updated_at":  "2012-01-01T12:00:00Z"
}
```
## OAuth認証
OAuth認証はHerokuのユーザが自動化やカスタマイズ、プラットフォームの使用を拡張するために権限付与されたクライアントを表します。さらなる情報のためには、[Heroku OAuth ドキュメント](https://devcenter.heroku.com/articles/oauth)を確認してください。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>access_token:expires_in</strong></td><td><em>number</em></td><td>OAuthのアクセストークンが失効するまでの秒数</td><td><code>7200</code></td></tr>
<tr><td><strong>access_token:id</strong></td><td><em>uuid</em></td><td>このOAuthのアクセストークンのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>access_token:token</strong></td><td><em>string</em></td><td>実際のOAuthのアクセストークン</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
<tr><td><strong>client:id</strong></td><td><em>uuid</em></td><td>OAuthで権限付与するクライアントのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>client:name</strong></td><td><em>string</em></td><td>OAuthで権限付与するクライアントの名前</td><td><code>"example"</code></td></tr>
<tr><td><strong>client:redirect_uri</strong></td><td><em>string</em></td><td>OAuth権限付与クライアントで権限を付与した後にリダイレクトするエンドポイント</td><td><code>"https://example.com/auth/heroku/callback"</code></td></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>OAuth認証が作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>description</strong></td><td><em>string</em></td><td>このOAuth認証のヒューマンフレンドリーな説明</td><td><code>"sample authorization"</code></td></tr>
<tr><td><strong>grant:code</strong></td><td><em>string</em></td><td>OAuth認、権限付加用のコード</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
<tr><td><strong>grant:expires_in</strong></td><td><em>datetime</em></td><td>この認証が無効化される日付</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>grant:id</strong></td><td><em>uuid</em></td><td>この認証付加のユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>OAuth認証のユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>refresh_token:expires_in</strong></td><td><em>number</em></td><td>OAuthのリフレッシュトークンが失効するまでの秒数; リフレッシュトークンが`null`ならずっと失効しなくなるでしょう</td><td><code>7200</code></td></tr>
<tr><td><strong>refresh_token:id</strong></td><td><em>uuid</em></td><td>この認証のリフレッシュトークンに対するユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>refresh_token:token</strong></td><td><em>string</em></td><td>実際のOAuthのリフレッシュトークン</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
<tr><td><strong>scope</strong></td><td><em>array[string]</em></td><td>OAuth認証が許可するアクセスのスコープ</td><td><code>["global"]</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>OAuth認証が更新される日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
</table>
### OAuth認証の作成
```
POST /oauth/authorizations
```
#### 必須パラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>scope</strong></td><td><em>array[string]</em></td><td>OAuth認証が許可するアクセスのスコープ</td><td><code>["global"]</code></td></tr>
</table>
#### オプションのパラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>client:id</strong></td><td><em>uuid</em></td><td>OAuthで権限付与するクライアントのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>description</strong></td><td><em>string</em></td><td>このOAuth認証のヒューマンフレンドリーな説明</td><td><code>"sample authorization"</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X POST https://api.heroku.com/oauth/authorizations \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"client\":{\"id\":\"01234567-89ab-cdef-0123-456789abcdef\"},\"description\":\"sample authorization\",\"scope\":[\"global\"]}"
```
#### レスポンス
```
HTTP/1.1 201の作成d
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "access_token": {
    "expires_in": "7200",
    "id":         "01234567-89ab-cdef-0123-456789abcdef",
    "token":      "01234567-89ab-cdef-0123-456789abcdef"
  },
  "client": {
    "id":           "01234567-89ab-cdef-0123-456789abcdef",
    "name":         "example",
    "redirect_uri": "https://example.com/auth/heroku/callback"
  },
  "created_at":    "2012-01-01T12:00:00Z",
  "description":   "sample authorization",
  "grant": {
    "code":       "01234567-89ab-cdef-0123-456789abcdef",
    "expires_in": "2012-01-01T12:00:00Z",
    "id":         "01234567-89ab-cdef-0123-456789abcdef"
  },
  "id":            "01234567-89ab-cdef-0123-456789abcdef",
  "refresh_token": {
    "expires_in": "7200",
    "id":         "01234567-89ab-cdef-0123-456789abcdef",
    "token":      "01234567-89ab-cdef-0123-456789abcdef"
  },
  "scope":         ["global"],
  "updated_at":    "2012-01-01T12:00:00Z"
}
```
### OAuth認証の一覧
```
GET /oauth/authorizations
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/oauth/authorizations \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "access_token": {
      "expires_in": "7200",
      "id":         "01234567-89ab-cdef-0123-456789abcdef",
      "token":      "01234567-89ab-cdef-0123-456789abcdef"
    },
    "client": {
      "id":           "01234567-89ab-cdef-0123-456789abcdef",
      "name":         "example",
      "redirect_uri": "https://example.com/auth/heroku/callback"
    },
    "created_at":    "2012-01-01T12:00:00Z",
    "description":   "sample authorization",
    "grant": {
      "code":       "01234567-89ab-cdef-0123-456789abcdef",
      "expires_in": "2012-01-01T12:00:00Z",
      "id":         "01234567-89ab-cdef-0123-456789abcdef"
    },
    "id":            "01234567-89ab-cdef-0123-456789abcdef",
    "refresh_token": {
      "expires_in": "7200",
      "id":         "01234567-89ab-cdef-0123-456789abcdef",
      "token":      "01234567-89ab-cdef-0123-456789abcdef"
    },
    "scope":         ["global"],
    "updated_at":    "2012-01-01T12:00:00Z"
  }
]
```
### OAuth認証の情報
```
GET /oauth/authorizations/{authorization_id}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/oauth/authorizations/$AUTHORIZATION_ID \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "access_token": {
    "expires_in": "7200",
    "id":         "01234567-89ab-cdef-0123-456789abcdef",
    "token":      "01234567-89ab-cdef-0123-456789abcdef"
  },
  "client": {
    "id":           "01234567-89ab-cdef-0123-456789abcdef",
    "name":         "example",
    "redirect_uri": "https://example.com/auth/heroku/callback"
  },
  "created_at":    "2012-01-01T12:00:00Z",
  "description":   "sample authorization",
  "grant": {
    "code":       "01234567-89ab-cdef-0123-456789abcdef",
    "expires_in": "2012-01-01T12:00:00Z",
    "id":         "01234567-89ab-cdef-0123-456789abcdef"
  },
  "id":            "01234567-89ab-cdef-0123-456789abcdef",
  "refresh_token": {
    "expires_in": "7200",
    "id":         "01234567-89ab-cdef-0123-456789abcdef",
    "token":      "01234567-89ab-cdef-0123-456789abcdef"
  },
  "scope":         ["global"],
  "updated_at":    "2012-01-01T12:00:00Z"
}
```
### OAuth認証の削除
```
DELETE /oauth/authorizations/{authorization_id}
```
#### Curlの例
```term
$ curl -n -Xの削除 https://api.heroku.com/oauth/authorizations/$AUTHORIZATION_ID \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "access_token": {
    "expires_in": "7200",
    "id":         "01234567-89ab-cdef-0123-456789abcdef",
    "token":      "01234567-89ab-cdef-0123-456789abcdef"
  },
  "client": {
    "id":           "01234567-89ab-cdef-0123-456789abcdef",
    "name":         "example",
    "redirect_uri": "https://example.com/auth/heroku/callback"
  },
  "created_at":    "2012-01-01T12:00:00Z",
  "description":   "sample authorization",
  "grant": {
    "code":       "01234567-89ab-cdef-0123-456789abcdef",
    "expires_in": "2012-01-01T12:00:00Z",
    "id":         "01234567-89ab-cdef-0123-456789abcdef"
  },
  "id":            "01234567-89ab-cdef-0123-456789abcdef",
  "refresh_token": {
    "expires_in": "7200",
    "id":         "01234567-89ab-cdef-0123-456789abcdef",
    "token":      "01234567-89ab-cdef-0123-456789abcdef"
  },
  "scope":         ["global"],
  "updated_at":    "2012-01-01T12:00:00Z"
}
```
## OAuthクライアント
OAuthクライアントはHerokuのユーザが自動化やカスタマイズ、プラットフォームの使用を拡張するために権限付与するためのアプリケーションです。さらなる情報のためには、[Heroku OAuth ドキュメント](https://devcenter.heroku.com/articles/oauth)を確認してください。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>OAuthクライアントの作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>OAuthクライアントのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>name</strong></td><td><em>string</em></td><td>OAuthクライアントの名前</td><td><code>"example"</code></td></tr>
<tr><td><strong>redirect_uri</strong></td><td><em>string</em></td><td>OAuthクライアントを使って認証した後にリダイレクトするエンドポイント</td><td><code>"https://example.com/auth/heroku/callback"</code></td></tr>
<tr><td><strong>secret</strong></td><td><em>string</em></td><td>このクライアント下でOAuthの権限を保持するために使われるシークレット</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>OAuthクライアントが更新された時の日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
</table>
### OAuthクライアントの作成
```
POST /oauth/clients
```
#### 必須パラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>name</strong></td><td><em>string</em></td><td>OAuth client name</td><td><code>"example"</code></td></tr>
<tr><td><strong>redirect_uri</strong></td><td><em>string</em></td><td>endpoint for redirection after authorization with OAuth client</td><td><code>"https://example.com/auth/heroku/callback"</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X POST https://api.heroku.com/oauth/clients \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"name\":\"example\",\"redirect_uri\":\"https://example.com/auth/heroku/callback\"}"
```
#### レスポンス
```
HTTP/1.1 201の作成d
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at":   "2012-01-01T12:00:00Z",
  "id":           "01234567-89ab-cdef-0123-456789abcdef",
  "name":         "example",
  "redirect_uri": "https://example.com/auth/heroku/callback",
  "secret":       "01234567-89ab-cdef-0123-456789abcdef",
  "updated_at":   "2012-01-01T12:00:00Z"
}
```
### OAuthクライアントの一覧
```
GET /oauth/clients
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/oauth/clients \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "created_at":   "2012-01-01T12:00:00Z",
    "id":           "01234567-89ab-cdef-0123-456789abcdef",
    "name":         "example",
    "redirect_uri": "https://example.com/auth/heroku/callback",
    "secret":       "01234567-89ab-cdef-0123-456789abcdef",
    "updated_at":   "2012-01-01T12:00:00Z"
  }
]
```
### OAuthクライアントの情報
```
GET /oauth/clients/{client_id}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/oauth/clients/$CLIENT_ID \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at":   "2012-01-01T12:00:00Z",
  "id":           "01234567-89ab-cdef-0123-456789abcdef",
  "name":         "example",
  "redirect_uri": "https://example.com/auth/heroku/callback",
  "secret":       "01234567-89ab-cdef-0123-456789abcdef",
  "updated_at":   "2012-01-01T12:00:00Z"
}
```
### OAuthクライアントの更新
```
PATCH /oauth/clients/{client_id}
```
#### オプションのパラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>name</strong></td><td><em>string</em></td><td>OAuth client name</td><td><code>"example"</code></td></tr>
<tr><td><strong>redirect_uri</strong></td><td><em>string</em></td><td>endpoint for redirection after authorization with OAuth client</td><td><code>"https://example.com/auth/heroku/callback"</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X PATCH https://api.heroku.com/oauth/clients/$CLIENT_ID \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"name\":\"example\",\"redirect_uri\":\"https://example.com/auth/heroku/callback\"}"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at":   "2012-01-01T12:00:00Z",
  "id":           "01234567-89ab-cdef-0123-456789abcdef",
  "name":         "example",
  "redirect_uri": "https://example.com/auth/heroku/callback",
  "secret":       "01234567-89ab-cdef-0123-456789abcdef",
  "updated_at":   "2012-01-01T12:00:00Z"
}
```
### OAuthクライアントの削除
```
DELETE /oauth/clients/{client_id}
```
#### Curlの例
```term
$ curl -n -Xの削除 https://api.heroku.com/oauth/clients/$CLIENT_ID \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at":   "2012-01-01T12:00:00Z",
  "id":           "01234567-89ab-cdef-0123-456789abcdef",
  "name":         "example",
  "redirect_uri": "https://example.com/auth/heroku/callback",
  "secret":       "01234567-89ab-cdef-0123-456789abcdef",
  "updated_at":   "2012-01-01T12:00:00Z"
}
```

## OAuthトークン

OAuthトークンは権限付与されたクライアントにアクセスを提供し、自動化やカスタマイズ、プラットフォームの使用を拡張するための権限付与をHerokuのユーザの代わりに行います。さらなる情報のためには、[Heroku OAuth ドキュメント](https://devcenter.heroku.com/articles/oauth)を確認してください。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>authorization:id</strong></td><td><em>uuid</em></td><td>OAuthトークンの認証のユニークID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>access_token:expires_in</strong></td><td><em>number</em></td><td>OAuthのアクセストークンが失効するまでの秒数</td><td><code>2592000</code></td></tr>
<tr><td><strong>access_token:id</strong></td><td><em>uuid</em></td><td>OAuthのアクセストークンのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>access_token:token</strong></td><td><em>string</em></td><td>OAuthのアクセストークンの内容</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
<tr><td><strong>client:secret</strong></td><td><em>string</em></td><td>トークンを保持するために使われるOAuthクライアントのシークレット</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>OAuthトークンが作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>grant:code</strong></td><td><em>string</em></td><td>OAuthのWebアプリケーションの認証から取得した認可コード</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
<tr><td><strong>grant:type</strong></td><td><em>string</em></td><td>認可リクエストのタイプ。`authorization_code`または`refresh_token`</td><td><code>"authorization_code"</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>OAuthトークンのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>refresh_token:expires_in</strong></td><td><em>number</em></td><td>OAuthのリフレッシュトークンが失効するまでの秒数; リフレッシュトークンが`null`ならずっと失効しなくなるでしょう</td><td><code>2592000</code></td></tr>
<tr><td><strong>refresh_token:id</strong></td><td><em>uuid</em></td><td>OAuthのリフレッシュトークンのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>refresh_token:token</strong></td><td><em>string</em></td><td>リフレッシュトークンの内容</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
<tr><td><strong>session:id</strong></td><td><em>string</em></td><td>OAuthトークンセッションのユニークなID</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>OAuthトークンが更新された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>user:id</strong></td><td><em>uuid</em></td><td>ユーザのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
</table>
### OAuthトークンの作成
```
POST /oauth/tokens
```
#### 必須パラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>grant:type</strong></td><td><em>string</em></td><td>type of grant requested, one of `authorization_code` or `refresh_token`</td><td><code>"authorization_code"</code></td></tr>
</table>
#### オプションのパラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>client:secret</strong></td><td><em>string</em></td><td>OAuth client secret used to obtain token</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
<tr><td><strong>grant:code</strong></td><td><em>string</em></td><td>grant code recieved from OAuth web application authorization</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
<tr><td><strong>refresh_token:token</strong></td><td><em>string</em></td><td>content of OAuth refresh token</td><td><code>"01234567-89ab-cdef-0123-456789abcdef"</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X POST https://api.heroku.com/oauth/tokens \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"client\":{\"secret\":\"01234567-89ab-cdef-0123-456789abcdef\"},\"grant\":{\"code\":\"01234567-89ab-cdef-0123-456789abcdef\",\"type\":\"authorization_code\"},\"refresh_token\":{\"token\":\"01234567-89ab-cdef-0123-456789abcdef\"}}"
```
#### レスポンス
```
HTTP/1.1 201の作成d
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "authorization": {
    "id": "01234567-89ab-cdef-0123-456789abcdef"
  },
  "access_token": {
    "expires_in": 2592000,
    "id":         "01234567-89ab-cdef-0123-456789abcdef",
    "token":      "01234567-89ab-cdef-0123-456789abcdef"
  },
  "created_at":    "2012-01-01T12:00:00Z",
  "id":            "01234567-89ab-cdef-0123-456789abcdef",
  "refresh_token": {
    "expires_in": 2592000,
    "id":         "01234567-89ab-cdef-0123-456789abcdef",
    "token":      "01234567-89ab-cdef-0123-456789abcdef"
  },
  "session": {
    "id": "01234567-89ab-cdef-0123-456789abcdef"
  },
  "updated_at":    "2012-01-01T12:00:00Z",
  "user": {
    "id": "01234567-89ab-cdef-0123-456789abcdef"
  }
}
```
## プラン
プランはアプリケーションに追加されるであろうアドオンの、異なる設定を表しています。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>プランが作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>description</strong></td><td><em>string</em></td><td>プランの説明</td><td><code>"Heroku Postgres Dev"</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>プランのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>name</strong></td><td><em>string</em></td><td>プランのユニークな名前</td><td><code>"heroku-postgresql:dev"</code></td></tr>
<tr><td><strong>price:cents</strong></td><td><em>number</em></td><td>プランの単位当たりの価格（セント）</td><td><code>0</code></td></tr>
<tr><td><strong>price:unit</strong></td><td><em>string</em></td><td>プランの価格の単位</td><td><code>"month"</code></td></tr>
<tr><td><strong>state</strong></td><td><em>string</em></td><td>プランのリリース状態</td><td><code>"public"</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>プランが更新された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
</table>
### プランの一覧
```
GET /addon-services/{addon_service_id_or_name}/plans
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/addon-services/$ADDON_SERVICE_ID_OR_NAME/plans \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "created_at":  "2012-01-01T12:00:00Z",
    "description": "Heroku Postgres Dev",
    "id":          "01234567-89ab-cdef-0123-456789abcdef",
    "name":        "heroku-postgresql:dev",
    "price": {
      "cents": 0,
      "unit":  "month"
    },
    "state":       "public",
    "updated_at":  "2012-01-01T12:00:00Z"
  }
]
```
### プランの情報
```
GET /addon-services/{addon_service_id_or_name}/plans/{plan_id_or_name}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/addon-services/$ADDON_SERVICE_ID_OR_NAME/plans/$PLAN_ID_OR_NAME \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at":  "2012-01-01T12:00:00Z",
  "description": "Heroku Postgres Dev",
  "id":          "01234567-89ab-cdef-0123-456789abcdef",
  "name":        "heroku-postgresql:dev",
  "price": {
    "cents": 0,
    "unit":  "month"
  },
  "state":       "public",
  "updated_at":  "2012-01-01T12:00:00Z"
}
```
## レートリミット
レートリミットはアカウントごとに保有しているリクエストトークンの数を表しています。このエンドポイントに対するリクエストはレートリミットとしてカウントされません。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>remaining</strong></td><td><em>number</em></td><td>現在のインターバルにおける許可されたリクエストの残り回数</td><td><code>2399</code></td></tr>
</table>
### レートリミットの一覧
```
GET /account/rate-limits
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/account/rate-limits \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "remaining": 2399
  }
]
```
## リージョン
リージョンはアプリケーションが実行されている地理的な場所を表します。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>リージョンが作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>description</strong></td><td><em>string</em></td><td>リージョンの説明</td><td><code>"United States"</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>このリージョンのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>name</strong></td><td><em>string</em></td><td>このリージョンのユニークな名前</td><td><code>"us"</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>リージョンが更新された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
</table>
### リージョンの一覧
```
GET /regions
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/regions \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "created_at":  "2012-01-01T12:00:00Z",
    "description": "United States",
    "id":          "01234567-89ab-cdef-0123-456789abcdef",
    "name":        "us",
    "updated_at":  "2012-01-01T12:00:00Z"
  }
]
```
### リージョンの情報
```
GET /regions/{region_id_or_name}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/regions/$REGION_ID_OR_NAME \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at":  "2012-01-01T12:00:00Z",
  "description": "United States",
  "id":          "01234567-89ab-cdef-0123-456789abcdef",
  "name":        "us",
  "updated_at":  "2012-01-01T12:00:00Z"
}
```
## リリース
リリースはHerokuのアプリケーション向けのコード、設定変数、そしてアドオンを表しています。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>リリースが作成された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>description</strong></td><td><em>string</em></td><td>このリリースの変更の説明</td><td><code>"Added new feature"</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>このリリースのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>リージョンが更新された日時</td><td><code>2012-01-01T12:00:00Z</code></td></tr>
<tr><td><strong>user:email</strong></td><td><em>string</em></td><td>リリースを作成したユーザのメールアドレス</td><td><code>"username@example.com"</code></td></tr>
<tr><td><strong>user:id</strong></td><td><em>uuid</em></td><td>リリースを作成したユーザのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>version</strong></td><td><em>number</em></td><td>リリースに割り当てられたユニークなバージョン</td><td><code>456</code></td></tr>
</table>
### リリースの一覧
```
GET /apps/{app_id_or_name}/releases
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/releases \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "created_at":  "2012-01-01T12:00:00Z",
    "description": "Added new feature",
    "id":          "01234567-89ab-cdef-0123-456789abcdef",
    "updated_at":  "2012-01-01T12:00:00Z",
    "user": {
      "email": "username@example.com",
      "id":    "01234567-89ab-cdef-0123-456789abcdef"
    },
    "version":     456
  }
]
```
### リリースの情報
```
GET /apps/{app_id_or_name}/releases/{release_id_or_version}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/releases/$RELEASE_ID_OR_VERSION \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "created_at":  "2012-01-01T12:00:00Z",
  "description": "Added new feature",
  "id":          "01234567-89ab-cdef-0123-456789abcdef",
  "updated_at":  "2012-01-01T12:00:00Z",
  "user": {
    "email": "username@example.com",
    "id":    "01234567-89ab-cdef-0123-456789abcdef"
  },
  "version":     456
}
```
## SSLエンドポイント
[SSL エンドポイント](https://devcenter.heroku.com/articles/ssl-endpoint) はHerokuのアプリケーションへのHTTPSトラフィック向けに独自のSSL証明書を発行する公開された場所です。これらのAPIを使ってSSLエンドポイントを利用する前にアプリケーションは`ssl:endpoint`アドオンをインストールする必要があることに注意してください。
### 属性
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>certificate_chain</strong></td><td><em>string</em></td><td>公開認証鍵チェーンの生の内容(例: .crt または .pem ファイル)</td><td><code>"-----BEGIN CERTIFICATE----- ..."</code></td></tr>
<tr><td><strong>cname</strong></td><td><em>string</em></td><td>CNAMEレコード, ドメインを刺すアドレス</td><td><code>"example.herokussl.com"</code></td></tr>
<tr><td><strong>created_at</strong></td><td><em>datetime</em></td><td>エンドポイントが作成された日時</td><td><code>2012-01-01T12:00:00-00:00</code></td></tr>
<tr><td><strong>id</strong></td><td><em>uuid</em></td><td>SSLエンドポイントのユニークなID</td><td><code>01234567-89ab-cdef-0123-456789abcdef</code></td></tr>
<tr><td><strong>name</strong></td><td><em>string</em></td><td>SSLエンドポイントのユニークな名前</td><td><code>"tokyo-1234"</code></td></tr>
<tr><td><strong>private_key</strong></td><td><em>string</em></td><td>秘密鍵の内容(例: .key ファイル)</td><td><code>"-----BEGIN RSA PRIVATE KEY----- ..."</code></td></tr>
<tr><td><strong>rollback</strong></td><td><em>boolean</em></td><td>ロールバックが実行されるべきかを示します</td><td><code>true</code></td></tr>
<tr><td><strong>updated_at</strong></td><td><em>datetime</em></td><td>エンドポイントが更新された日時</td><td><code>2012-01-01T12:00:00-00:00</code></td></tr>
</table>
### SSLエンドポイントの作成
```
POST /apps/{app_id_or_name}/ssl-endpoints
```
#### 必須パラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>certificate_chain</strong></td><td><em>string</em></td><td>公開認証鍵チェーンの生の内容(例: .crt または .pem ファイル)</td><td><code>"-----BEGIN CERTIFICATE----- ..."</code></td></tr>
<tr><td><strong>private_key</strong></td><td><em>string</em></td><td>秘密鍵の内容(例: .key ファイル)</td><td><code>"-----BEGIN RSA PRIVATE KEY----- ..."</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X POST https://api.heroku.com/apps/$APP_ID_OR_NAME/ssl-endpoints \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"certificate_chain\":\"-----BEGIN CERTIFICATE----- ...\",\"private_key\":\"-----BEGIN RSA PRIVATE KEY----- ...\"}"
```
#### レスポンス
```
HTTP/1.1 201の作成d
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "certificate_chain": "-----BEGIN CERTIFICATE----- ...",
  "cname":             "example.herokussl.com",
  "created_at":        "2012-01-01T12:00:00-00:00",
  "id":                "01234567-89ab-cdef-0123-456789abcdef",
  "name":              "tokyo-1234",
  "updated_at":        "2012-01-01T12:00:00-00:00"
}
```
### SSLエンドポイントの一覧
```
GET /apps/{app_id_or_name}/ssl-endpoints
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/ssl-endpoints \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
Content-Range: ids 01234567-89ab-cdef-0123-456789abcdef..01234567-89ab-cdef-0123-456789abcdef; max=200
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
[
  {
    "certificate_chain": "-----BEGIN CERTIFICATE----- ...",
    "cname":             "example.herokussl.com",
    "created_at":        "2012-01-01T12:00:00-00:00",
    "id":                "01234567-89ab-cdef-0123-456789abcdef",
    "name":              "tokyo-1234",
    "updated_at":        "2012-01-01T12:00:00-00:00"
  }
]
```
### SSLエンドポイントの情報
```
GET /apps/{app_id_or_name}/ssl-endpoints/{ssl_endpoint_id_or_name}
```
#### Curlの例
```term
$ curl -n -X GET https://api.heroku.com/apps/$APP_ID_OR_NAME/ssl-endpoints/$SSL_ENDPOINT_ID_OR_NAME \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "certificate_chain": "-----BEGIN CERTIFICATE----- ...",
  "cname":             "example.herokussl.com",
  "created_at":        "2012-01-01T12:00:00-00:00",
  "id":                "01234567-89ab-cdef-0123-456789abcdef",
  "name":              "tokyo-1234",
  "updated_at":        "2012-01-01T12:00:00-00:00"
}
```
### SSLエンドポイントの更新
Updates an SSL Endpoint with a new certificate and private key or [rolls back an SSL Endpoint](https://devcenter.heroku.com/articles/ssl-endpoint#undo) when the `rollback` parameter is given a value of `true`.

```
PATCH /apps/{app_id_or_name}/ssl-endpoints/{ssl_endpoint_id_or_name}
```
#### オプションのパラメータ
<table>
<tr><th>名前</th><th>タイプ</th><th>説明</th><th>例</th></tr>
<tr><td><strong>certificate_chain</strong></td><td><em>string</em></td><td>公開認証鍵チェーンの生の内容(例: .crt または .pem ファイル)</td><td><code>"-----BEGIN CERTIFICATE----- ..."</code></td></tr>
<tr><td><strong>private_key</strong></td><td><em>string</em></td><td>秘密鍵の内容(例: .key ファイル)</td><td><code>"-----BEGIN RSA PRIVATE KEY----- ..."</code></td></tr>
<tr><td><strong>rollback</strong></td><td><em>boolean</em></td><td>ロールバックが実行されるべきかを示します</td><td><code>true</code></td></tr>
</table>
#### Curlの例
```term
$ curl -n -X PATCH https://api.heroku.com/apps/$APP_ID_OR_NAME/ssl-endpoints/$SSL_ENDPOINT_ID_OR_NAME \
-H "Accept: application/vnd.heroku+json; version=3" \
-H "Content-Type: application/json" \
-d "{\"certificate_chain\":\"-----BEGIN CERTIFICATE----- ...\",\"private_key\":\"-----BEGIN RSA PRIVATE KEY----- ...\",\"rollback\":true}"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "certificate_chain": "-----BEGIN CERTIFICATE----- ...",
  "cname":             "example.herokussl.com",
  "created_at":        "2012-01-01T12:00:00-00:00",
  "id":                "01234567-89ab-cdef-0123-456789abcdef",
  "name":              "tokyo-1234",
  "updated_at":        "2012-01-01T12:00:00-00:00"
}
```
### SSLエンドポイントの削除
```
DELETE /apps/{app_id_or_name}/ssl-endpoints/{ssl_endpoint_id_or_name}
```
#### Curlの例
```term
$ curl -n -Xの削除 https://api.heroku.com/apps/$APP_ID_OR_NAME/ssl-endpoints/$SSL_ENDPOINT_ID_OR_NAME \
-H "Accept: application/vnd.heroku+json; version=3"
```
#### レスポンス
```
HTTP/1.1 200 OK
ETag: "0123456789abcdef0123456789abcdef"
Last-Modified: Sun, 01 Jan 2012 12:00:00 GMT
RateLimit-Remaining: 1200
```
```javascript
{
  "certificate_chain": "-----BEGIN CERTIFICATE----- ...",
  "cname":             "example.herokussl.com",
  "created_at":        "2012-01-01T12:00:00-00:00",
  "id":                "01234567-89ab-cdef-0123-456789abcdef",
  "name":              "tokyo-1234",
  "updated_at":        "2012-01-01T12:00:00-00:00"
}
```