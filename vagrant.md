# vargrant(Virtualbox)

## 1.  virtualboxのインストール

https://www.virtualbox.org/wiki/Downloads  
こっからダウンロードしてインストール

## 2. vagrantのインストール

http://www.vagrantup.com/downloads  
こっからダウンロードしてインストールする

## 3. vagrantの操作

### 3.1 box 操作

下記から使いたいOSを探す

http://www.vagrantbox.es/  
https://atlas.hashicorp.com/boxes/search  

**box追加**

```
vagrant box add centos64 http://developer.nrel.gov/downloads/vagrant-boxes/CentOS-6.4-x86_64-v20130427.box
```

**boxの削除**

```
vagrant box remove name
```

**boxの一覧**

```
vagrant box list 
```

### 3.2 インスタンス操作

**初期化**

Vagrantfileが作成される

```
vagrant init name
ex)
vagrant init chef/centos-6.5 
```

**起動**

```
vagrant up
```

**停止**

```
vagrant halt
vagrant halt --force
```

**ログイン**

```
vagrant ssh
```

**破棄**

```
vagrant destroy
```

**一時停止**

```
vagrant suspend
```

**復帰**

```
vagrant resume
```

**ステータス確認**

``` 
vagrant status
```

**Vagrantfileの変更**

Vagrantfileの変更後にreload

```
vagrant relaod
```

**ホスト名指定でのログイン**

```
$ vagrant ssh-config --host dev1 >> ~/.ssh/config
$ ssh dev1
```

### plugin(ロールバック0

**pluginをインストール**

```
vagrant plugin install sahara
```

**ロールバック**

```
$ vagrant sandbox on
$ # 何かする
$ # ( ﾟдﾟ ) 環境を汚染してしまう
$ vagrant sandbox rollback
$ # 元に戻って正しい作業
$ vagrant sandbox commit
$ # sandbox環境が反映
```
