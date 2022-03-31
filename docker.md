## document

http://docs.docker.jp/index.html

## コマンド

```
docker login
docker logout

docker system prune 不要なコンテナ/イメージの削除
-a 全て
-f 強制的

docker build -t [生成するイメージ名:タグ] [Dockerfileの場所] イメージの作成
-f dockerfile名の指定
```

### image系コマンド

```
docker image pull centos:7  イメージを取得
docker image pull gcr.io/tensorflow/tensorflow イメージ取得（url指定)
docker image pull centos -a   全てのタグ取得
docker image ls   イメージ表示
-a 全て表示
-q IDのみ表示
docker image inspect mysql:5.5  イメージの詳細表示
docker image tag nginx hoge/hoge:3 [アップロードするレジストリ] イメージにタグをつける
docker image rm nginx   イメージ削除
docker image prune   未使用イメージ削除
-a 全て
-f 強制的
docker image push  hoge/hoge:2  イメージプッシュ
docker image import exportしたtarファイルからイメージを作成
docker image save イメージをtar出力
docker image load saveしたtarからイメージを作成
```


### container系コマンド

```
docker container run -it --name=hoge centos /bin/cal コンテナ作成/起動
-a 標準出力などをアタッチ
-d バックグラウンド実行
-i コンテナの標準入力を開く
-t 端末デバイス使用
-h コンテナ自身のホスト名を指定
-p=[ip:ip] ホストとコンテナのポートをマッピング
-c= 使用するCPU比率(分母は1024)
-m= 使用するメモリ（m,g単位)
-v=[/dir:/dir] ホストとコンテナのディレクトリを共有
-e= 環境変数を指定
-u= ユーザ名またはUIDを指定
--env-file= 環境変数をファイル名で指定
--workdir= 作業ディレクトリを指定
--name= コンテナに名前をつける
--rm コンテナ実行後に自動削除
--restart= コンテナ実行結果で再実行を行うコマンド
--add-host=hostname:ip コンテナの/etc/hostsに追加
--dns= コンテナのDNSサーバを指定
docker container start コンテナ起動
docker container stop コンテナ停止
docker container restart コンテナ再起動
docker container pause コンテナ一時停止
docker container unpause コンテナ再開
docker container rm コンテナ削除
docker container ls コンテナ表示
-a 全て表示
-q idのみ表示
-f= 表示結果をフィルタリング
docker container stats コンテナの稼働状況確認
docker container top コンテナのプロセス状況確認
docker container port コンテナのポート状況確認
docker container rename コンテナ名の変更
docker container cp コンテナ内のファイルをコピー
docker container diff コンテナ操作の差分確認
docker container commit コンテナからイメージ作成
docker container export コンテナからtarファイル出力
docker container logs コンテナのログ表示
```

### network系コマンド

```
docker network ls ネットワーク表示
docker network create ネットワーク作成
docker network connect ネットワークへ接続
docker network disconnect ネットワークから切断
docker network inspect ネットワーク状態表示
docker network rm ネットワーク削除
```

## dockerコマンド詳細

### dockerコンテナを作成

**書式**

```
$ docker run [オプション] [--name ｛コンテナー名｝] ｛イメージ名｝[:｛タグ名｝] [コンテナーで実行するコマンド] [引数]
```

タグ名は省略でき--nameオプションおよびコンテナ名を省略すると、ランダムなコンテナ名となる

**主なオプション**

```
-d：バックグラウンドで実行。デフォルトはフォアグラウンドで実行

-i：コンテナーの標準入力を開く。/bin/bashなどでコンテナーを操作する際に指定

-t：tty（端末デバイス）を確保する。/bin/bashなどでコンテナーを操作する際に指定

-p ｛ホストのポート番号｝:｛コンテナーのポート番号｝：Dockerサーバーのホストとポートマッピングを構成
```

**実行例**

```
# フォアグラウンドで実行
$ sudo docker run -it --name centos_test centos /bin/bash
# バックグラウンドで実行
$ sudo docker run -d -p 80:80 --name centos_test centos
```

### Dockerイメージを作成

**書式**

```
docker commit ｛コンテナー名|コンテナーID｝ [｛ユーザー名｝/]｛イメージ名｝
```

**実行例**

```
$ sudo docker commit centos_test taka/centos
```


### docker hubにアップロードする例

```
$ docker run -t -i busy box
$ docker ps -l
$ docker commit 78730deca022 taka512/mybusybox
$ ducker run -ti taka512/mybusybox
sh-takahashi-m:.ssh sh-takahashi$ docker login
Username: taka512
Password: 
Email: xx
WARNING: login credentials saved in /Users/sh-takahashi/.docker/config.json
Login Succeeded
```

## 設定

## Dockerfile

1行につき1つの操作を｛命令｝と｛引数｝でスペース区切りで記述。「#」から始まる行はコメントとして処理。

```
# コメント
｛命令｝ ｛引数｝
```

**命令一覧**

| 命令 | 用途 |
| ------ | ------ |
| FROM | ベースイメージの指定 |
| LABEL| ラベルを指定(作成者の情報など） |
| RUN | イメージを作成するためのコマンド実行 |
| CMD |コンテナでのコマンド実行 |
| ENTRYPOINT | コンテナでのコマンド実行(run時に実行される） |
| ONBUILD | ビルド完了後に実行される命令(ベースイメージとして利用) |
| EXPOSE | ポートのエクスポート |
| ENV | 環境変数の指定 |
| ADD | ホスト(orリモート)のファイルディレクトリをコンテナ内に追加 |
| COPY | ホストのファイルディレクトリをコンテナ内に追加 |
| VOLUME | ホストのディレクトリをコンテナ内にマウント |
| USER | Dockerfile内のコマンド実行ユーザの指定 |
| WORKDIR | 作業ディレクトリの指定 |
| ARG | Dockerfile内の変数を設定 |
| STOPSIGNAL | コンテナ終了時に送信するシグナルの設定 |
| HEALTHCHECK | コンテナ内のプロセスのヘルスチェック |
| SHELL | デフォルトシェルの指定 |

**実行例**


```
# Dockerfileを作成
$ echo 'Hello!' > index.html
$ vi Dockerfile  
FROM centos
MAINTAINER taka512 <kapu512@gmail.com>
RUN yum install -y epel-release
RUN yum install -y nginx
ADD ./index.html /usr/share/nginx/html/
ENTRYPOINT /usr/sbin/nginx -g 'daemon off;' -c /etc/nginx/nginx.conf

# Dockerfileを実行
$ sudo docker build -t taka/test1:1.0 .

# image作成確認
$ sudo docker images
REPOSITORY          TAG                 IMAGE ID            CREATED              VIRTUAL SIZE
taka/test1          1.0                 729d4c7d7ee0        About a minute ago   347.7 MB

# 起動
$ sudo  docker run -d --name nginx3 -p 80:80 taka/test1:1.0

# 起動確認
$ sudo  docker ps
CONTAINER ID        IMAGE               COMMAND                CREATED             STATUS              PORTS                NAMES
0e49edb9afd4        taka/test1:1.0      "/bin/sh -c '/usr/sb   7 seconds ago       Up 5 seconds        0.0.0.0:80->80/tcp   nginx3
```

## マルチステージビルド

生成過程のコンテナと実行環境をわけて実行環境のコンテナサイズを削減する

```
FROM golang AS builder
RUN xxxx

FROM xxxx
COPY --from=builder /xxx .
ENTRYPOINT ["./xxx"]
```

# docker-compose

## コマンド

```
docker-compose up コンテナ生成/起動
-d バックグラウンド実行
--build ビルド
docker-compose stop コンテナ停止
docker-compose ps コンテナの確認
docker-compose logs コンテナログ一覧
docker-compose run コンテナ実行
docker-compose start コンテナ起動
docker-compose stop コンテナ停止
docker-compose restart コンテナ再起動
docker-compose pause コンテナ中断
docker-compose unpause コンテナ再開
docker-compose port 公開ポートの表示
docker-compose config 構成の確認
docker-compose kill 実行中コンテナの強制停止
docker-compose rm コンテナ削除
docker-compose down リソースの削除
```

## 設定

設定例

```
version: 3.3
services:
  web:
    build: .
  redis:
    image: redis
  tty: true  # デーモン起動
```

## 項目

```
version docker engineのバージョンを指定する。（3.3ならdocker engineは17.xxみたいな事）
ports ホストとコンテナのポートのマッピング
expose ホストとコンテナのポートのマッピング(連携コンテナ内のみの設定）
depends_on サービス起動の依存設定
environment 環境変数指定
env_file 環境変数をファイルで指定
container_name コンテナ名設定
labels コンテナ情報の設定
volumes ホストディレクトリをコンテナにマウント
volumes_from volmes設定の継承
```


## link

- [docker handboox](https://shimo5.me/post/2020-09-07/)
- [Dockerに関するキャッシュたち](https://zenn.dev/masibw/articles/57a47a7381b9b3)
- [Docker Desktop for Mac の遅い問題を解決 2022](https://qiita.com/ryuring/items/47d52e6c07f1ac24d065)
