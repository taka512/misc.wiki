# Nginxについてあれこれ

# インストール

PHPサーバとしてPHP FPMと共に

## yum repo作成

```
// vi /etc/yum.repos.d/nginx.repo 
[nginx]
name=nginx repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=0
enabled=1
```

## インストール

    # yum install zlib-devel pcre-devel openssl-devel // 依存するモジュールのインストール
    # yum install nginx
    # chkconfig  nginx on
    // php 使えるようにする
    # yum install php-fpm
    # chkconfig php-fpm on
    # service php-fpm start
    // 設定ファイルを書き換える
    # service nginx start

**参考**

    # nginxからリバースプロクシすると127.0.0.1になってしまうが
    # 下記を入れるとforward~からホスト名をとってきてくれる
    # 今回は入れてない
    # aptitude install libapache2-mod-rpaf 
    # /etc/init.d/nginx start

## 設定

    // vi /etc/nginx/conf.d/default.conf 
    server {
        listen       80;
        server_name  localhost;
        root         /usr/share/nginx/html;
        index        index.php;
        charset      utf-8;
        access_log   /var/log/nginx/host.access.log;
        error_log    /var/log/nginx/host.error.log;

        #error_page  404              /404.html;
        location / {
            if (!-e $request_filename) {
                rewrite ^/(.*)$ /app_dev.php?q=$1 last;
            }
        }

        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   /usr/share/nginx/html;
        }

        # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
        location ~ \.php$ {
            # fastcgi_pass    unix:/var/run/php5-fpm.sock;
            fastcgi_pass    127.0.0.1:9000;
            fastcgi_index   index.php;
            include         fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        location ~ /\.ht {
            deny  all;
        }
    }

   // /etc/php-fpm.d/www.conf