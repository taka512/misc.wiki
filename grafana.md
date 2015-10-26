# Grafana

## 1. 基礎知識

### インストール

ダウンロードしたファイルをドキュメントルートにコピーすれば良い

```
$ wget http://grafanarel.s3.amazonaws.com/grafana-1.9.0.tar.gz
$ tar xvfz grafana-1.9.0.tar.gz
$ cp grafana-1.9.0 /home/grafana
```

### 環境値

```
/etc/sysconfig/grafana-server
```

### 設定ファイル

```
/etc/grafana/grafana.ini
```

### ログ

```
/var/log/grafana/grafana.log
```

### データ(sqllite)

```
/var/lib/grafana/grafana.db
```

### ログイン

初期はadmin/adminでログインできる


## 2. データソースをinfluxdbに変更

「Data Sources」からgrafanaの設定を追加





