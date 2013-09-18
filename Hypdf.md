[HyPDF](http://addons.heroku.com/hypdf)は、PDFドキュメントを使った作業のための道具を全て取り揃えてあなたに提供する[アドオン](http://addons.heroku.com)です。HyPDFを使うと以下の事が出来るようになります : 

* 美しく、複雑なPDFドキュメントをなじみのあるHTML,CSS,そしてJavaScriptを使って作れます。
* どんな数のページや著者、PDFのバージョンなどが含まれているPDFファイルでも、情報を完全に集めることができます。
* PDFファイルをプレーンテキストに変換する事ができます。
* PDFファイルからあるページを引き抜く事ができます。
* ２つのPDFファイルを一つにすることができます。

更に、HyPDFはあなたが用意した自分のAWS S3バケットに、作成したPDFをアップロードする事が出来ます。

HyPDFはシンプルなAPI経由でのアクセスが可能で、Rubyのクライアントライブラリをサポートしていますが、HTTPリクエストの作成がサポートされているどんな言語からも利用可能です。

## アドオンの配備

HyPDFはコマンドライン経由でHerokuのアプリケーションに付加することができます : 

<div class="callout">
利用可能なプランの一覧は<a href="http://addons.heroku.com/hypdf">ここ</a>で確認できます。
</div>

```term
$ heroku addons:add hypdf
-----> Adding hypdf to sharp-mountain-4005... done, v18 (free)
```

一度HyPDFが追加されると、`HYPDF_USER`と`HYPDF_PASSWORD`の設定がアプリ内の設定として出来るようになり、HyPDF APIを使うのに必要な名前とパスワードが含まれます。これは、`heroku config:get`コマンドを使って確認する事が出来ます。

```term
$ heroku config:get HYPDF_USER
app123@heroku.com
```

### 環境設定

アドオンを追加した後は、ローカルで設定変数を置き換えて、あなたの開発環境でサービスを利用できるようにする必要があります。

<div class="callout">
再利用性は悪いですが、`export HYPDF_USER=123@heroku.com`という風にローカルの環境変数を設定するのも可能です。
</div>

[Foreman](config-vars#local-setup)を使うことで、アプリケーションの[Procfile](procfile)の中で指定されている処理構成を信頼性のある形で設定、実行できます。Foremanは設定変数を.envファイルから読み取ります。以下のコマンドを使って、HyPDFの変数の値をHerokuの設定から`.env`へ回収し、追加してください。

```term
$ heroku config -s | grep HYPDF_ >> .env
$ more .env
```

<p class="warning">
証明書と他の重要な設定値はソースコントロール内にコミットされるべきではありません。Gitの中では、.envファイルは除くようにしてください。`echo .env >> .gitignore`
</p>

## Ruby/Railsでの使用

Ruby/Rails アプリケーションは`Gemfile`の中でHyPDFクライアントライブラリを以下の通り含める必要があります。

```ruby
gem 'hypdf', '~> 1.0.2'
```

アプリケーションの依存ファイルをbundlerを使って更新します。

```term
$ bundle install
```

`htmltopdf`メソッドを、あなたのHTML/URLと[オプションのパラメータ](#api-reference)を使って呼び出して、直接あなたのドキュメントを取得してください。Tip: 開発中は[test](#test-mode)オプションを使ってください。

```ruby
@hypdf = HyPDF.htmltopdf(
    '<html><body><h1>Title</h1></body></html>',
    orientation: 'Landscape',
    copies: 2,
    # ... other options ...
)

# ユーザにpdfを送信
send_data(
    @hypdf[:pdf],
    filename: "pdf_with_#{@hypdf[:pages]}_pages.pdf",
    type: 'application/pdf'
)
```

[Github](https://github.com/redfield/hypdf_example_app)上にRailsのサンプルアプリケーションがあります。

## 他の言語での使用

HyPDFは[API reference](#api-reference)の章で説明するHTTP APIを経由してアクセス可能です。`HYPDF_USER` と `HYPDF_PASSWORD` の変数は`heroku config`の出力の中で見つける事が出来るでしょう。

ここにはNode.jsの例があります([request](https://github.com/mikeal/request)を使っています);

```javascript
var request = require('request'),
    fs = require("fs");

// Create PDF and upload it to AWS S3
request.post(
    'https://www.hypdf.com/htmltopdf',
    {
        json: {
            user: 'HYPDF_USER',
            password: 'HYPDF_PASSWORD',
            content: '<html><body><h1>Title</h1></body></html>',
            margin_left: '0.5in',
            grayscale: true,
            bucket: 'YOUR_BUCKET_NAME',
            key: 'some_file_name.pdf',
            public: true
        }
    },
    function (error, response, body) {
        if (!error && response.statusCode == 200) {
            console.log('Public URL: ', body.url);
            console.log('Nubmer of pages: ', response.headers['hypdf-pages']);
        }
    }
);
```

## API リファレンス

### htmltopdf

Ruby:

```ruby
@hypdf = HyPDF.htmltopdf(
    '<html><body><h1>Title</h1></body></html>',
    orientation: 'Landscape',
    copies: 2,
    # ... other options ...
)
# => {pdf: BINARY_PDF_DATA, pages: 1, page_size: "792 x 612 pts (letter)", pdf_version: 1.4}
```

Other languages:

```javascript
URL: 'https://www.hypdf.com/htmltopdf'
Method: 'POST'
Content-Type: 'application/json'
Parameters: {content: 'HTML', user: 'HYPDF_USER', password: 'HYPDF_PASSWORD'}
Result: 'BINARY_PDF_DATA'
```

オプションのパラメータは直接渡すか、HTML内の特別なメタタグを通して渡す事が出来ます。

```html
<meta name="hypdf-option_name" content="value" />
```

オプションのパラメータ:
    
<table>
    <thead>
        <tr>
            <th>Option name</th>
            <th>Possible value</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>test</td>
            <td>true, false</td>
            <td><a href="#test-mode">テストモード</a>を使うか設定します。</td>
        </tr>
        <tr>
            <td>bucket</td>
            <td>String</td>
            <td>作成したPDFを<a href="#uploading-to-aws-s3">アップロード</a>するAWS S3のバケット名です。</td>
        </tr>
        <tr>
            <td>key</td>
            <td>String</td>
            <td>ファイル名です。</td>
        </tr>
        <tr>
            <td>public</td>
            <td>true, false</td>
            <td>アップロードされたファイルにみんながアクセス可能かを設定します。</td>
        </tr>
        <tr>
            <td>callback</td>
            <td>String (URL)</td>
            <td><a href="#asynchronous-creation">バックグラウンド</a>でPDFを作成し、このURLに結果を返します。</td>
        </tr>
        <tr>
            <td>disable_links</td>
            <td>true</td>
            <td>もしあれば、リンクをプレインテキストとして描画します。</td>
        </tr>
        <tr>
            <td>no_collate</td>
            <td>true</td>
            <td>もしあれば、複数部数を印刷する際に部単位での印刷をしなくなります。</td>
        </tr>
        <tr>
            <td>copies</td>
            <td>Integer</td>
            <td>PDFファイルとして生成する部数です。(デフォルトは1)</td>
        </tr>
        <tr>
            <td>grayscale</td>
            <td>true</td>
            <td>もしあれば, PDFをグレースケールで生成します。</td>
        </tr>
        <tr>
            <td>lowquality</td>
            <td>true</td>
            <td>低品質のpdf/psで生成されます。結果のドキュメントの容量を節約するのに役立ちます。</td>
        </tr>
        <tr>
            <td>margin_bottom</td>
            <td>String ("0.5in", "15mm", "2cm" etc)</td>
            <td>ページの底辺のマージンを設定します。(デフォルトは"0.75in")</td>
        </tr>
        <tr>
            <td>margin_left</td>
            <td>String ("0.5in", "15mm", "2cm" etc)</td>
            <td>ページの左辺のマージンを設定します。(デフォルトは"0.75in")</td>
        </tr>
        <tr>
            <td>margin_right</td>
            <td>String ("0.5in", "15mm", "2cm" etc)</td>
            <td>ページの右辺のマージンを設定します。(デフォルトは"0.75in")</td>
        </tr>
        <tr>
            <td>margin_top</td>
            <td>String ("0.5in", "15mm", "2cm" etc)</td>
            <td>ページの上辺のマージンを設定します。(デフォルトは"0.75in")</td>
        </tr>
        <tr>
            <td>orientation</td>
            <td>Landscape, Portrait</td>
            <td>印刷方向を設定します。(デフォルトは"Portrait")</td>
        </tr>
        <tr>
            <td>page_height</td>
            <td>String ("8.27in", "297mm", "21cm" etc)</td>
            <td>ページの高さです。</td>
        </tr>
        <tr>
            <td>page_width</td>
            <td>String ("8.27in", "297mm", "21cm" etc)</td>
            <td>ページの幅です。</td>
        </tr>
        <tr>
            <td>page_size</td>
            <td>A0..B10, C5E, Comm10E, DLE, Executive, Folio, Ledger, Legal, Letter, Tabloid</td>
            <td>用紙サイズを設定します。(デフォルトは"Letter")</td>
        </tr>
        <tr>
            <td>title</td>
            <td>String</td>
            <td>生成されたPDFファイルのタイトルを設定します。(特に指定がない場合は、始めの書類のタイトルが適応されます)</td>
        </tr>
        <tr>
            <td>no_background</td>
            <td>true</td>
            <td>もしあれば、背景を印刷しないようにします。</td>
        </tr>
        <tr>
            <td>cookie</td>
            <td>String ("name value")</td>
            <td>クッキーを付与します(繰り返し使えます)</td>
        </tr>
        <tr>
            <td>custom_header</td>
            <td>String ("name value")</td>
            <td>HTTPヘッダを付与します(繰り返し使えます)</td>
        </tr>
        <tr>
            <td>no_custom_header_propagation</td>
            <td>true</td>
            <td>もしあれば、custom_headerによって指定されたHTTPヘッダをそれぞれのリソースのリクエストに対して付与しなくします。</td>
        </tr>
        <tr>
            <td>encoding</td>
            <td>String</td>
            <td>入力用のデフォルトのテキストエンコーディングを設定します。(デフォルトは"UTF-8")</td>
        </tr>
        <tr>
            <td>no_images</td>
            <td>true</td>
            <td>もしあれば、画像を読み込んだり、印刷したりしません。</td>
        </tr>
        <tr>
            <td>disable_javascript</td>
            <td>true</td>
            <td>もしあれば、ページのjavascriptの実行も許可しません。</td>
        </tr>
        <tr>
            <td>javascript_delay</td>
            <td>Integer</td>
            <td>javascriptの終了まで待つ時間をミリ秒で指定します。(デフォルトは200)</td>
        </tr>
        <tr>
            <td>no_stop_slow_scripts</td>
            <td>true</td>
            <td>もしあれば, 遅いjavascriptでも止めずに待ちます。</td>
        </tr>
        <tr>
            <td>run_script</td>
            <td>String (code)</td>
            <td>ページが読み込まれた後に、実行できるjavascriptを記述します。(繰り返し使えます)</td>
        </tr>
        <tr>
            <td>minimum_font_size</td>
            <td>Integer</td>
            <td>最小フォントサイズを指定します。</td>
        </tr>
        <tr>
            <td>page_offset</td>
            <td>Integer</td>
            <td>始まりのページ番号を指定します。(デフォルトは0)</td>
        </tr>
        <tr>
            <td>password</td>
            <td>String</td>
            <td>HTTP認証のパスワードです。</td>
        </tr>
        <tr>
            <td>username</td>
            <td>String</td>
            <td>HTTP認証のユーザ名です。</td>
        </tr>
        <tr>
            <td>user_style_sheet</td>
            <td>String</td>
            <td>全てのページに読み込まれる、スタイルシートのURLを指定します。</td>
        </tr>
        <tr>
            <td>window_status</td>
            <td>String</td>
            <td>ページの描画前に、window.statusがこの文字列と同じになるまで待ちます。</td>
        </tr>
        <tr>
            <td>zoom</td>
            <td>Float</td>
            <td>この数値分だけズームをします(デフォルトは1)</td>
        </tr>
        <tr>
            <td>header_left</td>
            <td>String</td>
            <td>左寄せヘッダテキストを作成します。</td>
        </tr>
        <tr>
            <td>header_right</td>
            <td>String</td>
            <td>右寄せヘッダテキストを作成します。</td>
        </tr>
        <tr>
            <td>header_center</td>
            <td>String</td>
            <td>中央寄せヘッダテキストを作成します。</td>
        </tr>
        <tr>
            <td>header_font_name</td>
            <td>String</td>
            <td>ヘッダのフォント名を指定します。(デフォルトは Arial).</td>
        </tr>
        <tr>
            <td>header_font_size</td>
            <td>Integer</td>
            <td>ヘッダのフォントサイズを指定します。(デフォルトは 12).</td>
        </tr>
        <tr>
            <td>header_line</td>
            <td>true</td>
            <td>ヘッダの下に線を表示します。</td>
        </tr>
        <tr>
            <td>header_html</td>
            <td>String (URL of HTML document)</td>
            <td>HTMLで書かれたヘッダを作成します。(上で書かれている、header_*のオプションは全て上書きされます)</td>
        </tr>
        <tr>
            <td>header_spacing</td>
            <td>Float</td>
            <td>ヘッダと内容の間のスペースをmmで指定します。(デフォルトは 0).</td>
        </tr>
        <tr>
            <td>footer_left</td>
            <td>String</td>
            <td>左寄せフッタテキストを作成します。</td>
        </tr>
        <tr>
            <td>footer_right</td>
            <td>String</td>
            <td>右寄せフッタテキストを作成します。</td>
        </tr>
        <tr>
            <td>footer_center</td>
            <td>String</td>
            <td>中央寄せフッタテキストを作成します。</td>
        </tr>
        <tr>
            <td>footer_font_name</td>
            <td>String</td>
            <td>フッタのフォント名を指定します。(デフォルトは Arial).</td>
        </tr>
        <tr>
            <td>footer_font_size</td>
            <td>Integer</td>
            <td>フッタのフォントサイズを指定します。(デフォルトは 12).</td>
        </tr>
        <tr>
            <td>footer_line</td>
            <td>true</td>
            <td>フッタの下に線を表示します。</td>
        </tr>
        <tr>
            <td>footer_html</td>
            <td>String (URL of HTML document)</td>
            <td>HTMLで書かれたフッタを作成します。(上で書かれている、footer_*のオプションは全て上書きされます)</td>
        </tr>
        <tr>
            <td>footer_spacing</td>
            <td>Float</td>
            <td>内容とフッタの間のスペースをmmで指定します。(デフォルトは 0).</td>
        </tr>
    </tbody>
</table>

<div class="warning">header_* options do not work in test mode.</div>

### pdfinfo

Ruby:

```ruby
@hypdf = HyPDF.pdfinfo(
    '/path/to/file.pdf' # or instance of File class
)
# => {"Title"=>"Everyday Rails Testing with RSpec", "Author"=>"Aaron Sumner", "Creator"=>"LaTeX with hyperref package", "Producer"=>"xdvipdfmx (0.7.8)", "CreationDate"=>"Fri Aug  2 05", "32"=>"50 2013", "Tagged"=>"no", "Pages"=>"150", "Encrypted"=>"no", "Page size"=>"612 x 792 pts (letter)", "Optimized"=>"no", "PDF version"=>"1.5"}
```

Other languages:

```javascript
URL: 'https://www.hypdf.com/pdfinfo'
Method: 'POST'
Content-Type: 'multipart/form-data'
Parameters: {file: 'BINARY_PDF_DATA', user: 'HYPDF_USER', password: 'HYPDF_PASSWORD'}
Result: 'json'
```

### pdftotext

Ruby:

```ruby
@hypdf = HyPDF.pdftotext(
    '/path/to/file.pdf', # or instance of File class
    first_page: 2,
    last_page: 5,
    # ... other options ...
)
# => {text: "Everyday Rails Testing with RSpec\nA practical approach to test-driven..."}
```

Other languages:

```javascript
URL: 'https://www.hypdf.com/pdftotext'
Method: 'POST'
Content-Type: 'multipart/form-data'
Parameters: {file: 'BINARY_PDF_DATA', user: 'HYPDF_USER', password: 'HYPDF_PASSWORD'}
Result: 'json'
```

Optional parameters:
    
<table>
    <thead>
        <tr>
            <th>Option name</th>
            <th>Possible value</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>first_page</td>
            <td>Integer</td>
            <td>変換するページの開始位置を指定します。</td>
        </tr>
        <tr>
            <td>last_page</td>
            <td>Integer</td>
            <td>変換するページの終了位置を指定します。</td>
        </tr>
        <tr>
            <td>no_page_break</td>
            <td>true</td>
            <td>もしあれば, ページ間に改ページを挿入しません。</td>
        </tr>
        <tr>
            <td>crop_x</td>
            <td>Integer</td>
            <td>刈り取り領域の左上地点のX座標です。</td>
        </tr>
        <tr>
            <td>crop_y</td>
            <td>Integer</td>
            <td>刈り取り領域の左上地点のY座標です。</td>
        </tr>
        <tr>
            <td>crop_width</td>
            <td>Integer</td>
            <td>刈り取り領域の幅をピクセル数で表した物です</td>
        </tr>
        <tr>
            <td>crop_height</td>
            <td>Integer</td>
            <td>刈り取り領域の高さをピクセル数で表した物です</td>
        </tr>
    </tbody>
</table>

### pdfextract

Ruby:

```ruby
@hypdf = HyPDF.pdfextract(
    '/path/to/file.pdf', # or instance of File class
    last_page: 5,
    # ... other options ...
)
# => {pdf: BINARY_PDF_DATA}
```

Other languages:

```javascript
URL: 'https://www.hypdf.com/pdfextract'
Method: 'POST'
Content-Type: 'multipart/form-data'
Parameters: {file: 'BINARY_PDF_DATA', user: 'HYPDF_USER', password: 'HYPDF_PASSWORD'}
Result: 'BINARY_PDF_DATA'
```
    
Optional parameters:
    
<table>
    <thead>
        <tr>
            <th>Option name</th>
            <th>Possible value</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>first_page</td>
            <td>Integer</td>
            <td>引用するページの開始位置です。</td>
        </tr>
        <tr>
            <td>last_page</td>
            <td>Integer</td>
            <td>引用するページの終了位置です。</td>
        </tr>
        <tr>
            <td>test</td>
            <td>true, false</td>
            <td><a href="#test-mode">テストモード</a>を使用するか指定します。</td>
        </tr>
        <tr>
            <td>bucket</td>
            <td>String</td>
            <td>作成したPDFを<a href="#uploading-to-aws-s3">アップロードする</a>AWS S3上のバケット名を指定します。</td>
        </tr>
        <tr>
            <td>key</td>
            <td>String</td>
            <td>ファイル名を指定します。</td>
        </tr>
        <tr>
            <td>public</td>
            <td>true, false</td>
            <td>アップロードされたファイルが誰にでもアクセス可能かを指定します。</td>
        </tr>
    </tbody>
</table>

### pdfunite

Ruby:

```ruby
@hypdf = HyPDF.pdfunite(
    '/path/to/file1.pdf', # or instance of File class
    '/path/to/file2.pdf', # or instance of File class
    # ... other options ...
)
# => {pdf: BINARY_PDF_DATA}
```

Other languages:

```javascript
URL: 'https://www.hypdf.com/pdfunite'
Method: 'POST'
Content-Type: 'multipart/form-data'
Parameters: {file_1: 'BINARY_PDF_DATA', file_2: 'BINARY_PDF_DATA', user: 'HYPDF_USER', password: 'HYPDF_PASSWORD'}
Result: 'BINARY_PDF_DATA'
```
    
Optional parameters:
    
<table>
    <thead>
        <tr>
            <th>Option name</th>
            <th>Possible value</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>test</td>
            <td>true, false</td>
            <td><a href="#test-mode">テストモード</a>を使用するか指定します。</td>
        </tr>
        <tr>
            <td>bucket</td>
            <td>String</td>
            <td>作成したPDFを<a href="#uploading-to-aws-s3">アップロードする</a>AWS S3上のバケット名を指定します。</td>
        </tr>
        <tr>
            <td>key</td>
            <td>String</td>
            <td>ファイル名を指定します。</td>
        </tr>
        <tr>
            <td>public</td>
            <td>true, false</td>
            <td>アップロードされたファイルが誰にでもアクセス可能かを指定します。</td>
        </tr>
    </tbody>
</table>

## テストモード

開発中にはテストモードを使いたくなるかもしれません。これを使用すると、HyPDFはあなたの日毎のドキュメント生成量としてカウントしなくなります。

```ruby
@hypdf = HyPDF.pdfunite(
    '/path/to/file1.pdf', # or instance of File class
    '/path/to/file2.pdf', # or instance of File class
    test: true,
    # ... other options ...
)
```

## AWS S3 へのアップロード

HyPDFはあなたのAWS SCバケットへ作成したファイルをアップロードすることができます。しかしその前に、HyPDFに対してこれが出来るように権限を与える必要があります。

* あなたのAWSの[Security Credentials page](https://portal.aws.amazon.com/gp/aws/securityCredentials)へ訪問してください。
* "Account Identifiers"の部分からCanonical User IDをコピーしてください。 
* これを[アドオンダッシュボード](#dashboard)経由で、あなたのHyPDFアカウントに追加してください。
* [AWSコンソール](https://console.aws.amazon.com)へログインします。
* S3サービスを選んでください。
* HyPDFに書き込み権限を与えたいバケットの上で右クリックします。
* コンテキストメニューから、"Properties"をクリックします。
* Propertiesパネルで"Permissions"を選択肢、"Add bucket policy"ボタンをクリックしてください。
* 以下のポリシーを出てくるダイアログ内にペーストしてください。（`YOUR_BUCKET_NAME`は権限を与えたにバケット名に置き換えてください）

Policy:

```javascript
{
  "Version": "2008-10-17",
  "Statement": [
    {
      "Sid": "AddCannedAcl",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::495273932038:root"
      },
      "Action": [
        "s3:GetBucketAcl",
        "s3:PutObjectAcl",
        "s3:PutObject"
      ],
      "Resource": [
        "arn:aws:s3:::YOUR_BUCKET_NAME/*",
        "arn:aws:s3:::YOUR_BUCKET_NAME"
      ]
    }
  ]
}
```

これで、HyPDFメソッド内で`bucket`オプションが使えるようになりました : 

```ruby
@hypdf = HyPDF.htmltopdf(
    '<html><body><h1>Title</h1></body></html>',
    orientation: 'Landscape',
    # ... other options ...
    bucket: 'YOUR_BUCKET_NAME',
    key: 'some_file_name.pdf', # optional
    public: true # optional, generate public readable URL
)
# => { url: "https://s3.amazonaws.com/YOUR_BUCKET_NAME/some_file_name.pdf", pages: 1, page_size: "792 x 612 pts (letter)", pdf_version: 1.4, bucket: "YOUR_BUCKET_NAME", key: "some_file_name.pdf"}
```

## 非同期生成

書類が生成されるまで、アプリケーションをブロックしたり待機する必要はありません。HyPDFは非同期でもファイルをコントロールする事が出来ます。PDFの準備が整った段階で呼び出すコールバックURLを提供しています。

```ruby
def create
    @hypdf = HyPDF.htmltopdf(
        '<html><body><h1>Title</h1></body></html>',
        orientation: 'Landscape',
        # ... other options ...
        callback: 'http://www.your-application.com/save_pdf_url',
        bucket: 'YOUR_BUCKET_NAME',
        key: 'some_file_name.pdf',
        public: true
    )
end

# POST /save_pdf_url
def save_pdf_url
    if params[:error]
        puts params[:message]
    else
        # PDF url
        puts params[:url]
        # Number of pages
        puts request.headers['hypdf-pages']
    end
end
```

## パフォーマンス上の留意点と既知の問題

* 外部のリソースを使おうとしないでください。これらの読み込みは深刻なレベルで、PDFの生成時間を増加させます。
* スタイルとスクリプトは、 &lt;link&gt; タグを使って読み込む代わりに、&lt;style&gt; と &lt;script&gt; タグを使って埋め込んでください。
* 小さい画像を挿入するのに[Data URI](http://en.wikipedia.org/wiki/Data_URI_scheme)を使ってください。画像をData URIフォーマットに変換するツールはたくさんあります。(例: [filetobase64.com](http://filetobase64.com/))
* グレースケールのJPEG画像は使用しないでください。代わりにGIFやPNGを使いましょう。
* "opacity"と"font-size"のCSSプロパティを同じ要素に対して使用しないでください。この場合は、"opacity"の代わりに"background: rgba( 255, 0, 0, 0.5)" を使用してください。

## ダッシュボード

HyPDFダッシュボードでは現在の収支、使用状況の統計情報、そしてアドオンのニュースを確認できます。

ダッシュボードはコマンドラインからアクセス可能です : 

```term
$ heroku addons:open hypdf
Opening hypdf for sharp-mountain-4005…
```

または、[HerokuアプリケーションWebインタフェース](http://heroku.com/myapps)を訪問して、該当するアプリケーションを選択する事でもできます。HyPDFをアドオンメニューから選択してください。

## プラン間での移行

`heroku addons:upgrade`コマンドを使って、新しいプランへ移行してみましょう。
Use the `heroku addons:upgrade` command to migrate to a new plan.

```term
$ heroku addons:upgrade hypdf:giga
-----> Upgrading hypdf:giga to sharp-mountain-4005... done, v18
Your plan has been updated to: hypdf:giga
```

## アドオンの削除

HyPDFはコマンドライン経由で削除可能です。

<div class="warning">これですべての関連するデータが削除され、元に戻す事はできません！</div>

```term
$ heroku addons:remove hypdf
-----> Removing hypdf from sharp-mountain-4005... done, v20 (free)
```

## サポート

HyPDFのサポートと実行時の問題の全ては、[Heroku Support channels](support-channels)経由で送信されることが想定されています。サポートしていないことに関する問題や、製品に関するフィードバックは[support@hypdf.com](mailto:support@hypdf.com)から受け付けています。
