# virtualenv

## 概要

pythonの環境切替のvirtualenvについて記す


## インストール

    pip install virtualenv


## 仮想環境の作成

    $ virtualenv --no-site-packages ~/.virtualenv

※ 「.virtualenv」は環境の作成先を好きに指定

※ 「--no-site-packages」は大元のpythonパッケージに依存しない

**python2.7の場合**

    $ virtualenv -p /usr/local/bin/python2.7 --no-site-packages ~/.flask27

## 仮想環境の実行

    $ source ~/.virtualenv/bin/activate

## 仮想環境の停止

    $ source ~/.virtualenv/bin/deactivate 