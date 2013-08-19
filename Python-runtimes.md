<div class="note" markdown="1">
もし、Heroku上のPythonに関して質問がある場合は、[Herokuのフォーラム上のPython](https://discussion.heroku.com/category/python)の中で議論することを検討してみてください。HerokuとコミュニティベースであるPythonの両方の専門家がそこにはいます。
</div>

PythonアプリケーションをHerokuへプッシュするときは、Python 2.7.4がデフォルトで使用されます : 

    -----> No runtime.txt provided; assuming python-2.7.4.
    -----> Preparing Python runtime (python-2.7.4)
    -----> Installing Distribute (0.6.36)
    -----> Installing Pip (1.3.1)
    -----> Installing dependencies using Pip (1.3.1)

## 特定の実行系の指定

アプリケーションを実行するために使われるPythonは、任意のバージョンを指定することができます。この機能は`runtime.txt`ファイルの存在によって利用可能になります。

    :::term
    $ cat runtime.txt
    python-3.3.2

コミットして、Herokuへプッシュする際に、Python 3.3.2が検出されたことを確認できるでしょう : 

    -----> Heroku receiving push
    -----> Python app detected
    -----> Preparing Python runtime (python-3.3.2)
    -----> Installing Distribute (0.6.36)
    -----> Installing Pip (1.3.1)
    -----> Installing dependencies using Pip (1.3.1)
    ...

## サポートされている実行系

サポートされている実行系の中には、以下が含まれています : 

- python-2.7.4
- python-3.3.2
- pypy-1.9 (experimental)

サポートされていない実行系も同様に指定することができます(2.4.4-3.3.2)。しかし、私たちはPython 2.7.4 と 3.3.2の使用のみを推奨し、サポートします。

## ランタイムの変更

もしあなたが、もともとのビルドから違うPythonの実行系を指定した場合、アプリケーションのビルドキャッシュは破棄されます。