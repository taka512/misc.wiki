# dockerコマンド

## 情報表示

```
## List Docker CLI commands
docker
docker container --help

## Display Docker version and info
docker --version
docker version
docker info

## List Docker images
docker image ls

## List Docker containers (running, all, all in quiet mode)
docker container ls
docker container ls --all
docker container ls -aq
```

## 操作

```
docker build -t friendlyhello .  # Create image using this directory's Dockerfile
docker run -p 4000:80 friendlyhello  # Run "friendlyname" mapping port 4000 to 80
docker run -d -p 4000:80 friendlyhello         # Same thing, but in detached mode
docker container ls                                # List all running containers
docker container ls -a             # List all containers, even those not running
docker container stop <hash>           # Gracefully stop the specified container
docker container kill <hash>         # Force shutdown of the specified container
docker container rm <hash>        # Remove specified container from this machine
docker container rm $(docker container ls -a -q)         # Remove all containers
docker image ls -a                             # List all images on this machine
docker image rm <image id>            # Remove specified image from this machine
docker image rm $(docker image ls -a -q)   # Remove all images from this machine
docker login             # Log in this CLI session using your Docker credentials
docker tag <image> username/repository:tag  # Tag <image> for upload to registry
docker push username/repository:tag            # Upload tagged image to registry
docker run username/repository:tag                   # Run image from a registry
```


## dockerのイメージを取得

Hubからダウンロードしたイメージはローカルキャッシュと呼ぶ

**書式**

```
docker pull ｛イメージ名｝:｛タグ名｝
```

**イメージ名**

イメージは下記から探す。大体のイメージにはlatestタグが設定されている

https://registry.hub.docker.com/


**実行例**

```
# CentOSの最新イメージをダウンロード
$ sudo docker pull centos:latest
```

## ローカルキャッシュ一覧を表示

```
$ sudo docker images
```

## dockerコンテナを作成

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

## dockerコンテナを起動

**書式**

```
docker start [-i] ｛コンテナー名｝|｛コンテナーID｝
```




## dockerコンテナ一覧

```
$ sudo docker ps -a
```

## Dockerイメージを作成

**書式**

```
docker commit ｛コンテナー名|コンテナーID｝ [｛ユーザー名｝/]｛イメージ名｝
```

**実行例**

```
$ sudo docker commit centos_test taka/centos
```

## Dockerコンテナを停止

```
$ sudo docker stop 
```

## Dockerコンテナ/イメージを削除

```
# コンテナを削除
$ sudo docker rm centos_test
# イメージを削除
$ sudo docker rmi taka/centos
```

## Docker中断/再開

exitだと終了するので中断はctrl～で抜けて再接続したい場合はattachする

```
# 中断
$ Ctrl+p, Ctrl+q
# 再開
$ sudo docker attach centos_test
```

# docker hubにアップロードする例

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

# コンテナ定義の作成

## 参考

dockerイメージのダイエット  
https://blog.hanhans.net/2017/12/13/multistage-php-build/

## Dockerfile

1行につき1つの操作を｛命令｝と｛引数｝でスペース区切りで記述。「#」から始まる行はコメントとして処理。

```
# コメント
｛命令｝ ｛引数｝
```

**命令一覧**

| 命令 | 用途 |
| ------ | ------ |
| FROM | 元となるDockerイメージの指定 |
| MAINTAINER | 作成者の情報 |
| RUN | コマンドの実行 |
| ADD | ファイル／ディレクトリの追加 |
| CMD | コンテナーの実行コマンド 1 |
| ENTRYPOINT | コンテナーの実行コマンド 2 |
| WORKDIR | 作業ディレクトリの指定 |
| ENV | 環境変数の指定 |
| USER | 実行ユーザーの指定 |
| EXPOSE | ポートのエクスポート |
| VOLUME | ボリュームのマウント |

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

※ 「CMD」の場合は「docker run」で実行するコマンドを上書きできるが、「ENTRYPOINT」の場合は上書きできない


## tips


「docker build」では「Dockerfile」の1行ごとにシェルが起動してDockerイメージに操作を行うため、カレントディレクトリや環境変数の変更が引き継がれない
カレントディレクトリは「Dockerfile」の「WORKDIR」、環境変数は「ENV」で指定