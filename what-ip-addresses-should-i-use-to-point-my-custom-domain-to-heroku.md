Herokuのルーティングスタックは、いつでも変更可能なIPアドレスのコレクションを使います。
アプリの場所をさし示すのに`A`レコードを使うことは、サポートされていません。
ドメインが常にルーティングメッシュへ正しく場所をさし示すことを保証するために、
`CNAME`レコードを使い、サブドメイン(例：`www.example.org`における`www`)を設定して下さい。:

<table>
  <tr>
    <th style="text-align: left">アプリの実行環境が…</th>
    <th style="text-align: left">サブドメインを以下へCNAMEします</th>
  </tr>
  <tr>
    <td style="text-align: left"><a href="cedar">Cedar</a></td>
    <td style="text-align: left">yourapp.heroku<b>app</b>.com</td>
  </tr>
  <tr>
    <td style="text-align: left"><a href="bamboo">Bamboo</a></td>
    <td style="text-align: left">yourapp.heroku.com</td>
  </tr>
</table>

裸の (または「むき出しの(bare)」、「頂上の(apex)」) ドメイン (例：`example.org`) は
[稼働率と動作可能時間の影響](avoiding-naked-domains-dns-arecords)のため、避けるべきです。

