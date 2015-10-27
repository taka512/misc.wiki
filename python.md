# Python メモ


## includeパスを見る

    import sys
    sys.path

## includeパスの追加

    export PYTHONPATH=/tmp/hoge

## virtualenvの更新

ImportError: cannot import name MAXREPEAT
みたいなエラーが出た場合、下記で更新すると治る

    $ virtualenv ~/.virtualenv/porunga/


## デバック

    import sys
    import sys.stdout
    from pprint import pprint

    pprint(a)
    print(arg, sep='', end='') と
    sys.stdout.write()
    sys.exit

## pip

### インストールされてるモジュール一覧


    $ pip freeze
    Django==1.3.7
    Fabric==1.7.0
    MySQL-python==1.2.4 
    flup==1.0.2
    paramiko==1.11.0
    pycrypto==2.6
    wsgiref==0.1.2

### リストからインストール

    pip install -r requirements.txt