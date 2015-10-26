# Git-daily

## 1. インストール

    pear channel-discover openpear.org
    pear install openpear/Git_Daily

## 2. 初期化

    $ git-daily init
    Your remote is [origin]
    Name master branch [master]:
    Name develop branch [develop]:
    Enter passphrase for key '/home/sh-takahashi/.ssh/id_rsa':
    
    git-daily completed to initialize.
    // 設定を確認
    $ git daily config

## 3. 修正フロー


### 3.1 修正手順

**1. チケットを切る**

redmineでチケットを切る

**2. ソース修正**

developにいる事を確認

    $ git branch -a
    * develop
      remotes/origin/HEAD -> origin/master
      remotes/origin/develop
      remotes/origin/master

修正ブランチを切る。ブランチ名の規則は以下の通り

feature/xxxx/yyyy

xxxx:チケット番号
yyyy:修正を識別する文字列

    $ git checkout -b feature/28765/daily_report
    Switched to a new branch 'future/28765/daily_report'

ここでソースを修正し、動作確認を行う。

    # developへ修正をマージする。
    $ git checkout develop
    $ git merge --no-ff feature/28765/daily_report
    $ git push origin develop
    # マージが完了したら修正ブランチを削除
    $ git branch -d feature/30758/faq_admin

### 3.2 リリース

通常はdevelopからチェックアウトしたソースを動作確認してリリースする。

    $ cd [ステージング]
    $ git pull origin develop
    $ git daily release open

ここで端末を使った動作確認。必要があればここで修正してコミットしても良い

動作確認が完了したら下記コマンドでmasterに修正が反映される。

    # このリリースに含まれるcommitと修正ファイルを確認
    $ git daily release list
    # masterへ反映&releaseブランチを削除
    $ git daily release close

open後動作確認を行い、問題があったら対象ファイルを修正後、コミットを行い
close前にsyncする必要がある。

    $ vi 
    $ git commit -a
    $ git daily release sync



### 3.3 hotfix

こちらはmasterからチェックアウトする緊急リリースの場合

    $ git daily hotfix open
    $ git daily hotfix sync
    $ git daily hotfix list
    $ git daily hotfix close

## 参考

http://labs.gree.jp/blog/2011/05/3528/

https://github.com/sotarok/git-daily