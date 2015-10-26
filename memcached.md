# memcached

## 1. 概要

memcachedについてメモ


## 3. 起動オプション


    ./memcached -vv -p 11222 -u nobody -m 16000 -c 40720 -C -U 0 -t 4 -b 4096

## 4. コマンドメモ

### キー一覧取得

    stats items
    stats cachedump 1 100