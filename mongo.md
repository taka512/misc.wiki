# mongo

## chefで作る

http://d.hatena.ne.jp/hiroppon/20130624/1372038213


## 1. インストール手順

ソースからの場合sconでビルド

### 1.0 g++のインストール

仮にc++インストールがされてなかった場合

   # yum install gcc*

### 1.1 sconsのインストール

sconsのソースは下記より取得できる

http://www.scons.org/

    $ cd scons-2.2.0/
    $ python setup.py build
    $ python setup.py install


### 1.2 mongodbのソースをインストール


    $ cd mongodb-src-r2.2.0
    $ scons .

### 1.3 git

    git clone https://github.com/mongodb/mongo.git

## 2. tips

プロセス落としたりして再起動してfindしても、下記のようにエラーになるので
手打ちでsetSlaceOkする必要がある

    SECONDARY> db.spot_search.find();
    error: { "$err" : "not master and slaveok=false", "code" : 13435 }
    SECONDARY> db.getMongo().setSlaveOk()
    not master and slaveok=false
    SECONDARY> db.spot_search.find();
    SECONDARY>

# バックアップリストア

*バックアップ*

    localhostのtest_dbをバックアップする
    $ mongodump --host localhost --db test_db
    
    localhostのtest_dbにあるtest_collectionをバックアップする
    $ mongodump --host localhost --db test_db --collection test_collection
    
    localhostのtest_dbにあるtest_collectionのユーザ"hiroki"をクエリ指定してバックアップする
    $ mongodump --host localhost --db test_db --collection test_collection -q {userName : 'hiroki'}

*リストア*

    バックアップしたtest_dbを全てリストアする
    $ mongorestore --host localhost --db test_db ./dump/test_db
    
    バックアップしたtest_dbのtest_collectionをリストアする
    $ mongorestore --host localhost --db test_db --collection test_collection  ./dump/test_db/test_collection.bson
