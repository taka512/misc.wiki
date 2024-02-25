GitHub actionについてあれこれ

## 基本

- 定義は「.github/workflows/」の下に作成
- Step
  - 違うシェルで実行するとおかしくなるものについては1つのStepにまとめる一択
  - ↑のような事情がないならば、見やすさ読みやすさを考えて区切っていけばOK
- Job
  - 違うマシン上で動かすことができないStepは1つのJob上にまとめる一択
  - ↑のような事情がないならば、Workflow自体がFAILしたときにどこからre-runさせるのが良いか？というのをもとにJobを分割する
- Workflow
  - 分けたいなと思ったときは分けるのが正解
  - 同一トリガで発火するWorkflowの間に実行順序を付けたいという場合にも、Reusable Workflowを利用してリファクタすれば別Workflowのままにすることができるので、無理やりWorkflowを結合しなくてもOK
  - StepとJobに複雑な条件分岐を入れるくらいなら、そもそもWorkflow自体を分けてしまうのが得策

### 記述例

```
name: CI

on:
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v2

      - name: Run a one-line script
        run: echo Hello, world!
```


### on書式

onはGitHubアクションが起動する条件を指定する

タグがプッシュされた場合

```
on:
  push:
    tags:
      - v*
```

masterブランチでPR作られたり、pushされた場合

```
on:
  # Triggers the workflow on push or pull request events but only for the master branch
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]
```

### composer

https://github.com/php-actions/composer

```
    steps:
      - name: Cache Composer dependencies
        uses: actions/cache@v2
        with:
          path: /tmp/composer-cache
          key: ${{ runner.os }}-${{ hashFiles('**/composer.lock') }}
      
      - uses: php-actions/composer@v6
```

### MySQL

```
jobs:
  job-with-mysql-8_0:
    runs-on: ubuntu-20.04
    services:
      db:
        image: mysql:8.0
        ports:
          - 3306:3306
        env:
          MYSQL_ROOT_PASSWORD: root_password
          MYSQL_DATABASE: foo
          MYSQL_USER: user1
          MYSQL_PASSWORD: user1_password
        options: >-
          --health-cmd "mysqladmin ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - name: Show Docker containers
        run: docker ps -a
      - name: Show databases for root user
        run: mysql --protocol=tcp -h localhost -P 3306 -u root -proot_password -e "SHOW DATABASES"
      - name: Show databases for user1
        run: mysql --protocol=tcp -h localhost -P 3306 -u user1 -puser1_password -e "SHOW DATABASES"
```


## link

### 基礎

- [Quickstart for GitHub Actions](https://docs.github.com/ja/actions/quickstart)
- [入門 GitHub Actions](https://tech.medpeer.co.jp/entry/2021/06/24/100000)

### 方法

- [GitHub ActionでDockerコンテナをビルドしてAmazon ECRに保存する](https://dev.classmethod.jp/articles/github-action-ecr-push/)
- [GitHub ActionsにおけるStep/Job/Workflow設計論](https://zenn.dev/hsaki/articles/github-actions-component)
- [Gitワークフロー設計について](https://tech.isid.co.jp/entry/2022/01/24/Git%E3%83%AF%E3%83%BC%E3%82%AF%E3%83%95%E3%83%AD%E3%83%BC%E8%A8%AD%E8%A8%88%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
- [GitHub Actions で簡単にバージョン番号付きリリースとリリースノートを作成する方法](https://zenn.dev/kounoike/articles/20220211-easy-generate-release-notes)
- [Github Actions チートシート](https://zenn.dev/masaaania/articles/c930f2f755a577)

### CI(テスト/デプロイ)

- [GitHub Actionsのワークフローを利用してクロスブラウザのE2Eテストを自動化する](https://moneyforward.com/engineers_blog/2019/11/06/e2e-test-automation/)
- [Slack ワークフロー × GitHub Actions で何時でも誰でも楽なステージングデプロイを実現する](https://tech.pepabo.com/2021/04/09/slack-and-github-actions/)
- [GitHub Actionsでデプロイを並列に実行させてCI/CDを高速化してみた](https://dev.classmethod.jp/articles/github-actions-parallel-deploy/)
- [GitHub ActionsからECSとECRへのCI/CDを最小権限で実行したい](https://dev.classmethod.jp/articles/github-actions-ecs-ecr-minimum-iam-policy/)
- [GitHub ActionsでDocker Buildするときのキャッシュテクニック](https://cockscomb.hatenablog.com/entry/2022/02/16/092538)
- [GitHub Actionsを使ってコンテナ版AWS Lambdaにデプロイしてみた](https://dev.classmethod.jp/articles/deploying-to-aws-lambda-container-using-github-actions/)

### その他

- [社内用GitHub Actionsのセキュリティガイドライン](https://engineering.mercari.com/blog/entry/20230609-github-actions-guideline/)
- [GitHub ActionsでAWSの永続的なクレデンシャルを渡すことなくIAM Roleが利用できるようになったようです](https://dev.classmethod.jp/articles/github-actions-without-permanent-credential/)
- [共同開発を始めるときに便利な 5 つの GitHub Actions](https://zenn.dev/matken/articles/5-github-actions-for-running-start)