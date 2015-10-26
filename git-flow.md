# Git-flow


## 1. インストール

    wget --no-check-certificate -q -O - https://github.com/nvie/gitflow/raw/develop/contrib/gitflow-installer.sh | env INSTALL_PREFIX=/web/httpd_pex/git/bin bash
    chmod -R 755 /web/httpd_pex/git/bin

    // .bashrc
    PATH='/web/httpd_pex/git/bin':$PATH

## 2. 導入

    $ git flow init
    
    Which branch should be used for bringing forth production releases?
        - master
    Branch name for production releases: [master]
    Branch name for "next release" development: [develop]
    
    How to name your supporting branch prefixes?
    Feature branches? [feature/]
    Release branches? [release/] 
    Hotfix branches? [hotfix/]
    Support branches? [support/]
    Version tag prefix? []
 

## 3. 修正フロー

**3.1 開始**

    $ git flow feature start helloworld

**3.2 修正**

    git add helloworld.pl
    git commit -m "HelloWorld"

**3.3 featureをdevelopにマージ**

    git flow feature finish helloworld

**3.4 developをoriginにpush**

    git push origin develop

**3.5 リリース**

    git flow release start 1.0.0
    // readmeなど修正
    git flow release finish 1.0.0

**3.6 確認**

    git tag
    git branch -a

**3.7 後始末**

    // ソースをプッシュ
    $ git push
    // タグをプッシュ
    $ git push origin 1.0.0
    
**3.8 hotfix**

    $ git flow hotfix start 1.0.1-bugfix
    $ vi helloworld.pl
    $ git commit helloworld.pl -m "Bugfix."
    $ git flow hotfix finish 1.0.1-bugfix 

**3.9 後始末**

    // ソースをプッシュ
    $ git push
    // タグをプッシュ
    $ git push origin 1.0.0

# 参考

http://wblo.me/ono/?p=21