# uWSGI

## インストール

    pip install uwsgi


## 起動

    uwsgi --ini uwsgi.ini

## 停止


    「ps -ef | grep uwsgi」コマンドで確認すると親プロセスとワーカー４プロセスが動いている事が確認できます。
    終了するには親プロセスを指定して「kill -9 [親プロセスID]」を実行します。