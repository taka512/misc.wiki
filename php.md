# phpについてあれこれ

# インストール

```
yum -y --enablerepo=remi-php72 install php php-devel php-mbstring php-pdo php-gd php-mysql php-xml
```

設定

```
# vi /etc/php.ini
default_charset = "UTF-8"
date.timezone = "Asia/Tokyo"
```
