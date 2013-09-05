Herokuへあなたのコードをプッシュするのを保証するために、私たちのGitのエンドポイントにあるあなたの[SSHフィンガープリント](http://en.wikipedia.org/wiki/Public_key_fingerprint)を認証させることができます。
<!-- In order to ensure you are pushing your code to Heroku you can verify your [SSH fingerprint](http://en.wikipedia.org/wiki/Public_key_fingerprint) of our Git endpoint.-->

手動での認証
----------------

現在のHerokuのSSH Git フィンガープリントは `8b:48:5e:67:0e:c9:16:47:32:f2:87:0c:1f:c8:60:ad` です。
<!-- The current Heroku SSH Git fingerprint is `8b:48:5e:67:0e:c9:16:47:32:f2:87:0c:1f:c8:60:ad`. -->

初めて`git push heroku master`をするときに、手動で提供されるSSHキーをこのフィンガープリントと一致させてください。
<!-- When you first `git push heroku master`, please manually match the provided SSH key to this fingerprint.  -->

私たちは将来にSSHキーを帰る**必要があります。** そのため、私たちはここの情報を常に最新になるよう更新をします。
<!-- Should we need to change our SSH key in the future we will keep this page updated with the latest information. -->

DNSによる認証
----------------

以下の行を ~/.ssh/config に加える事で、私たちの[SSHFP DNS](http://www.ietf.org/rfc/rfc4255.txt)レコードを利用できます。
<!-- You can make use of our [SSHFP DNS](http://www.ietf.org/rfc/rfc4255.txt) records by adding the
following lines to your ~/.ssh/config-->

    Host heroku.com
     VerifyHostKeyDNS yes

DNSSECは私たちのSSHFPレコードが信頼されるようにまだ完全に実装されていません。
そのため、最初の接続の際にフィンガープリントの認証を求められます。
<!-- Because DNSSEC is not fully implemented yet our SSHFP records are not
trusted so you will be prompted to acknowledge the fingerprint the
first time you connect: -->

    :::term
    $ git push heroku master
    > The authenticity of host 'heroku.com (50.19.85.132)' can't be established.
    > RSA key fingerprint is 8b:48:5e:67:0e:c9:16:47:32:f2:87:0c:1f:c8:60:ad.
    > Matching host key fingerprint found in DNS.
    > Are you sure you want to continue connecting (yes/no)?

続ける前に`matching host key fingerprint`があるのを確かめてください。
<!-- Ensure that the `matching host key fingerprint` is found before continuing. -->

その後の接続では、フィンガープリントの認証は求められないでしょう。
<!-- On subsequent requests you will not be prompted to confirm the fingerprint. -->

`VerifyHostKeyDNS yes`を足す事が、SSHFPレコードが毎回動くことで、itへ指示を出す度に微妙な量のオーバーヘッドを追加する事に注意してください。
<!-- Please note that adding `VerifyHostKeyDNS yes` will add a slight
amount of overhead to each Git operation as the SSHFP record will be
consulted each time. -->