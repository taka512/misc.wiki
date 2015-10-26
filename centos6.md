# centos6

cron
http://vividcode.hatenablog.com/entry/man-cron-and-crontab

linuxカーネルパラメータ
http://ebookfan.mobi/web/dev/linux/linux-kernel-tuning.html

# Centosインストール後の設定

## 1. アカウント追加

    # groupadd -g 500 common
    # useradd -u 500 -g 500 sh-takahashi
    # passwd sh-takahashi


## 2. yumを更新

    # yum update

## 3. sudoファイルにアカウント追加

下記1行を追加

    # vi /etc/sudoers
    or
    # visudo
    %common ALL=(ALL)       ALL
    
書式は以下

   ユーザ ホスト = (権限) コマンド

※sudo できるユーザの設定．"%" はグループを表す．ユーザ名を書く場合は "%" を付けない。

## 4. sshの設定


    # vi /etc/ssh/sshd_config
    # ポートを変更
    Port 10022
    # パスワードでのrootアカウントへのログインを不可
    PermitRootLogin without-password
    # パスワード無しでのログインを不許可
    PermitEmptyPasswords no
    # パスワードでのログインを許可
    PasswordAuthentication yes

再起動して設定を再度読込

    /etc/init.d/sshd restart


## 5. SELINUXをOFF

デフォルトでなっているはずだが念のため確認

    # vi /etc/selinux/config
    SELINUX=disabled

## 6. iptablesを設定

    #!/bin/sh
    
    /sbin/iptables -F
    /sbin/iptables -X
    
    /sbin/iptables -P INPUT DROP
    /sbin/iptables -P OUTPUT ACCEPT
    /sbin/iptables -P FORWARD DROP
    
    /sbin/iptables -A INPUT -i lo -j ACCEPT
    /sbin/iptables -A OUTPUT -o lo -j ACCEPT
    
    /sbin/iptables -A INPUT -s 10.0.0.0/8 -j DROP
    /sbin/iptables -A INPUT -s 172.16.0.0/12 -j DROP
    /sbin/iptables -A INPUT -s 192.168.0.0/16 -j DROP
    
    /sbin/iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT
    
    /sbin/iptables -A INPUT -p tcp --dport 10022 -j ACCEPT
    /sbin/iptables -A INPUT -p tcp --dport 80    -j ACCEPT
    /sbin/iptables -A INPUT -p tcp --dport 8080  -j ACCEPT
    /sbin/iptables -A INPUT -p tcp --dport 443  -j ACCEPT
    
    /etc/rc.d/init.d/iptables save
    
    /sbin/service iptables restart

## 7. ロケールの設定

    # vi /etc/sysconfig/i18n
    LANG="ja_JP.UTF-8"
    SUPPORTED="ja_JP.UTF-8:ja_JP:ja"
    SYSFONT="latarcyrheb-sun16"


# 参考

http://sakura.off-soft.net/blog/sakura_vps_centos_first_setup.html