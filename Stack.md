スタックは基本的なオペレーションシステム、言語の実行系と関連したライブラリを含んだ完全なデプロイ環境です。結果的に、異なったスタックは異なった実行環境をサポートします。

## スタックの概要

<table id="stack-compare" class="compare">
  <tr>
    <th class="icon">&nbsp;</th><th class="tech">Base Technology</th><th>REE 1.8.7</th><th>MRI 1.8.7</th><th>MRI 1.9.2</th><th>MRI 1.9.3</th><th>MRI 2.0.0</th><th>Node.js</th><th>Clojure</th><th>Java</th><th>Python</th><th>Scala</th>
  </tr>
  <tr id="celadon-cedar">
    <td markdown="1" class="icon">[Celadon Cedar](cedar)</td>
    <td class="tech">Ubuntu 10.04</td>
    <td>&nbsp;</td>
    <td><span class="check">&bull;</span></td>
    <td><span class="check">&bull;</span></td>
    <td><span class="check">&bull;</span></td>
    <td><span class="check">&bull;</span></td>
    <td><span class="check">&bull;</span></td>
    <td><span class="check">&bull;</span></td>
    <td><span class="check">&bull;</span></td>
    <td><span class="check">&bull;</span></td>
    <td><span class="check">&bull;</span></td>
  </tr>
  <tr id="badious-bamboo">
    <td markdown="1" class="icon">[Badious Bamboo](bamboo)</td>
    <td class="tech">Debian Lenny 5.0</td>
    <td><span class="check">&bull;</span></td>
    <td>&nbsp;</td>
    <td><span class="check">&bull;</span></td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
  </tr>
</table>

あなたがアプリケーションを配備できるスタックを[Cedar](cedar)と言います。既存のアプリケーションのためのスタックは、`stack`という[CLI](using-the-cli)コマンドを使う事で調べる事が出来ます。

    :::term
    $ heroku stack
      bamboo-mri-1.9.2
      bamboo-ree-1.8.7
    * cedar

このように、アプリケーションは[Celadon Cedar](cedar)の上で実行中です。

## Cedarへのマイグレート

ただのスタックからCedarへマイグレートすることは、アプリケーションがより柔軟でパワフルな実行系の利点を得られることを意味します。なぜならば、Cedarにマイグレートする上での重要な設計の違いは、ほとんどの処理を手作業で行えることだからです。

[Cedarへのマイグレーション](cedar-migration)に関するインストラクションは[ここ](cedar-migration)で確認できます。
