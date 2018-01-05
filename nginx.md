# Nginxについてあれこれ

# インストール

PHPサーバとしてPHP FPMと共にインストール設定する手順

## yum設定追加

```
// vi /etc/yum.repos.d/nginx.repo 
[nginx]
name=nginx repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=0
enabled=1
```

## インストール

**nginx**

```
# yum install nginx
```
nginxのグループをcommonに変更

```
usermod -g common nginx
```

サービス起動

```
# systemctl enable nginx.service
# systemctl start nginx.service
```

**php-fpm**

```
yum install --enablerepo=remi-php72 php-fpm
```

設定を変更

```
vi /etc/php-fpm.d/www.conf
user = nginx
group = common
listen = /var/run/php-fpm/php-fpm.sock
listen.owner = nginx
listen.group = common
```

サービス登録
```
systemctl start php-fpm.service
systemctl enable php-fpm.service
```

## 設定

とりあえず、phpが使えるだけの基本的な設定

```
# cat /etc/nginx/conf.d/default.conf
server {
    listen 80;
    server_name fudosan.online;
    root /usr/share/nginx/html/;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass unix:/var/run/php-fpm/php-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
        include fastcgi_params;
    }
}
```