# memcached

## 1. 概要

memcachedについてメモ


## 2. casについて

'cas('や'cas'かつfunctionでで検索してみてないしsfAdvMemcachedCacheにも関数が存在しないので
PeXでは利用していないと判断したので「-C」オプションをつけてメモリを節約するのもありかなと
思った。

ただ、データの持ち方が変わるのとレプリケーション設定してるのでたぶん両方のウェブサーバの
memcachedを落とさないと危険な気がするということで次のメンテぐらいで
「-C」オプションつけるの依頼したいなと思う


## 3. mixiの起動オプション


    ./memcached -vv -p 11222 -u nobody -m 16000 -c 40720 -C -U 0 -t 4 -b 4096

## 4. コマンドメモ

### キー一覧取得

    stats items
    stats cachedump 1 100