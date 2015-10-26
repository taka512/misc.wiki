# Redis

# 基本操作

## インストール

    wget http://redis.googlecode.com/files/redis-2.0.4.tar.gz
    tar xvzf redis-2.0.4.tar.gz
    cd redis-1.02
    make

## 起動

    ./redis-server
    // confを指定する場合
    ./redis-server redis.conf


## 接続

    ./redis-cli

# コマンド

コマンドリファレンス

http://redis.shibu.jp/commandreference/index.html#command-referenece

## データ設定

    SET foo 3

## データ取得

    GET foo

## 検索

    KEYS *o*
    KEYS t??
    KEYS *

## telnetでつなぐ場合

    $ telnet localhost 6379
    Trying ::1...
    telnet: connect to address ::1: Connection refused
    Trying 127.0.0.1...
    Connected to localhost.
    Escape character is '^]'.
    SET foo 3
    bar
    +OK
    GET foo
    $3
    bar

# 設定

設定値

http://redis.shibu.jp/admin/config.html

## レプリカの設定方法

    slaveof 192.168.1.1 6379