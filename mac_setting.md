# mac設定メモ

## 1. homebrew

**Homebrewのインストール**

    $ /usr/bin/ruby -e "$(curl -fsSL https://raw.github.com/gist/323731)"

**Homebrewのアップデート**

    $ brew update

## 2. Formula

https://github.com/mxcl/homebrew/wiki/Formula-Cookbook

HomebrewはFormulaと呼ばれるパッケージコンパイルのためのメタ情報を使ってパッケージ管理を行っている。

実態はrubyのスクリプト。

Formulaは以下に置かれる。

/usr/local/Library/Formula/


## 3. apache

apacheはFormulaのひな形を作る必要がある

    $ brew create http://ftp.jaist.ac.jp/pub/apache/httpd/httpd-2.2.21.tar.gz
    
    require 'formula'
    
    class Httpd < Formula
        url 'http://ftp.jaist.ac.jp/pub/apache/httpd/httpd-2.2.21.tar.gz'
        homepage ''
        md5 'b24ca6db942a4f8e57c357e5e3058d31'
    
        def install
            system "./configure", *configure_args
            system "make"
            system "make install"
        end
    
        def configure_args
            return [
                "--prefix=#{prefix}",
                "--disable-debug",
                "--disable-dependency-tracking",
                "--enable-so",
                "--enable-rewrite",
                "--mandir=#{man}",
             ]
        end
    end

最初はエディタが自動で起動するが後で修正したくなったら直接修正

    $ vi /usr/local/Library/Formula/httpd.rb


**インストール**

    brew install httpd

**apache起動**

環境設定＞共有のWeb共有にチェックを入れると起動する


## 4. mysql

**mysqlのインストール**

    $ brew install mysql
    $ unset TMPDIR
    $ mysql_install_db --verbose --user=`whoami` --basedir="$(brew --prefix mysql)" --datadir=/usr/local/var/mysql --tmpdir=/tmp

**mysql起動**

    $ cd /usr/local/Cellar/mysql/5.5.15 ;
    $ /usr/local/Cellar/mysql/5.5.15/bin/mysqld_safe &

**rootパスワード設定**

    $ /usr/local/Cellar/mysql/5.5.15/bin/mysqladmin -u root password '12345678'

**test**

    $ cd /usr/local/Cellar/mysql/5.5.15/mysql-test ;
    $ perl mysql-test-run.pl

**mysql停止**

    $ mysql.server stop

## 5. SourceTree

gitをGUIでいじれる
