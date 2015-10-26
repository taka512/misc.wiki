# Ubuntu設定メモ


# iptableの設定

ubuntuはufwというツールでiptableを設定する。

## 基本操作

    // システムでの有効化
    $ sudo ufw enable
    // システムでの無効化
    $ sudo ufw disable
    // 標準ですべてのアクセスを拒否(TIMEOUT)
    $ sudo ufw default DENY
    // 標準ですべてのアクセスを拒否(Refused)
    $ sudo ufw default REJECT
    // 現在の状態を確認
    $ sudo ufw status

## 設定

許可

    // 22番ポートのアクセスを許可
    $ sudo ufw allow 22
    // ssh(22番)ポートのアクセス許可
    $ sudo ufw allow ftp
    // TCPポート80でのアクセスを許可
    $ sudo ufw allow 80/tcp

許可の削除

    $ sudo ufw delete allow 22/tcp 


拒否

    // SSHアクセスを拒否
    $ sudo ufw deny ssh
    // UDFポート80でのアクセスを拒否
    $ sudo ufw deny 80/udf


マニアックな設定

    $ sudo ufw allow proto tcp from 192.168.1.0/24 to any port 22


    

