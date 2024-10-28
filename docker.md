## basic

[dockerのコマンド](docker-command)
[dockerの設定](docker-config)

### Docker build check

Dockerfileに問題がないか事前チェックする機能 [マニュアル](https://www.docker.com/ja-jp/blog/introducing-docker-build-checks/)

docker buildを走らせずにチェックする場合

```
docker build . --check
```

### docker scout quickview 

docker imageに脆弱性がないか確認する機能 [マニュアル](https://docs.docker.com/reference/cli/docker/scout/quickview/)

## link

- 基本
  - [docker公式ドキュメント](http://docs.docker.jp/index.html)
  - [docker handboox](https://shimo5.me/post/2020-09-07/)
  - [入門docker](https://y-ohgi.com/introduction-docker/)
  - [Dockerfile のベスト・プラクティス](http://docs.docker.jp/v19.03/develop/develop-images/dockerfile_best-practices.html)
  - [2024年版のDockerfileの考え方＆書き方](https://future-architect.github.io/articles/20240726a/)
  - [Terraform Course - Automate your AWS cloud infrastructure](https://www.youtube.com/watch?v=SLB_c_ayRMo&t=10s)
- パフォーマンス
  - [Dockerに関するキャッシュたち](https://zenn.dev/masibw/articles/57a47a7381b9b3)
  - [M1 Pro + Docker for Macが遅い](https://qiita.com/naomichi-y/items/1e676139e3f9fbc75d3c)
  - [Docker Desktop for Mac の遅い問題を解決 2022](https://qiita.com/ryuring/items/47d52e6c07f1ac24d065)
  - [Mutagen compose](https://qiita.com/JO95/items/15d01956ebf0b83fbdc4)
  - [「chmod」を不用意に使うとDockerイメージの容量が肥大化してしまう](https://gigazine.net/news/20220329-docker-copy-chmod-reduce-size/)
  - [Named Volume: Macで使うVS CodeとRemote Containerの性能を大幅改善](https://www.keisuke69.net/entry/2021/09/15/104532)
  - [Docker for Macの新しいファイルシステムVirtioFSを試してみた](https://zenn.dev/takc923/articles/1eb61e531e3704)
  - [virtiofs: Docker Desktop for Macを使ってる人はみんな今すぐvirtiofsを使うんだ！](https://www.keisuke69.net/entry/2022/03/25/083002)
- other
  - [docker compose v2](https://zenn.dev/miroha/articles/whats-docker-compose-v2)
  - [Multi-arch build and images, the simple way](https://www.docker.com/blog/multi-arch-build-and-images-the-simple-way/)
  - [Symfony Introducing Docker support](https://symfony.com/blog/introducing-docker-support)
  - [M1 mac上のDockerコンテナ内でChromiumを動かそうとしてやったこと＆やろうとしてること](https://blog.savanna.io/entry/2021/12/06/182102)
  - [M1 Mac で Docker を動かすための知識とノウハウ](https://zenn.dev/suzuki_hoge/books/2021-12-m1-docker-5ac3fe0b1c05de/viewer)
  - [hadolint](https://github.com/hadolint/hadolint)
  - [Docker Debugマニュアル](https://docs.docker.com/reference/cli/docker/debug/)
