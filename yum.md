# yumパッケージの設定方法

## 1. repo追加

### epel

    # rpm --import http://ftp.riken.jp/Linux/fedora/epel/RPM-GPG-KEY-EPEL
    # rpm -Uvh http://ftp.riken.jp/Linux/fedora/epel/6/i386/epel-release-6-6.noarch.rpm

### remi

    # rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-6.rpm   

yumが成功しなくなるので「--releasever=6」をつける必要がでてくる

### nginx

最新版のnginxをyumで入れるのに必要

    vi /etc/yum.repo.d/nginx.repo
    [nginx]
    name=nginx repo
    baseurl=http://nginx.org/packages/rhel/$releasever/$basearch/
    gpgcheck=0
    enabled=1


## 2. パッケージインストール

### 2.1 mysql

    # yum --enablerepo=remi --releasever=6 install mysql-devel mysql-server
    # chkconfig mysqld on
    # /etc/init.d/mysqld start


### 2.2 php

    # yum --enablerepo=remi --releasever=6 install php-cli php-devel php-mbstring php-mysql php-pear php-xml php-pdo
    # yum install pcre-devel
    # pecl install APC
    // /etc/php.ini
    extension=apc.so

### 2.3 nginx

インストール

    # yum -y –enablerepo=nginx install nginx

アップデート

    # yum -y –enablerepo=nginx update nginx
