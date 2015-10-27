# Fabric

python製deployツール


## インストール

    pip install fabric


## コマンド

### run

リモートホストでコマンド実行

    from fabric.api import env,run
    // コマンド実行
    output = run('command')
    // 連続して実行
    run('source hoge && command')


### sudo

リモートホストでsudoしてコマンド実行

    from fabric.api import sudo, settings
    sudo("command", user="username")
    // 
    with settings(sudo_user="username"):
        sudo("command")

### local

ローカルホストでコマンド実行

    from fabric.api import local
    local("command") 

### get/put

ファイルをリモートホストから送受信

    from fabric.api import local, put, get
    // アップロード
    put('local', 'remote', mode=0755)
    // ダウンロード
    get('remote', 'remote')


### prompt

ユーザに入力を聞く

    // 正規表現でバリデート
    release = prompt("what name new release?", validate="^[a-zA-Z0-9]+$")
    // 数値でバリデート
    number = prompt("Proxy port:", validate=int)
    // デフォルト指定
    name = prompt('username:', default='taka512')

### cd/lcd

リモートでcdする場合はcd関数、ローカルでcdする場合はlcd関数

    from fabric.api import cd, lcd
    with cd('hoge'):
        local('pwd')
        run('pwd')

    with lcd('hoge'):
        local('pwd')
        run('pwd')

### abort

    from fabric.api import abort
        abort('not implement')

### 状態保持

    from fabric.api import prefix
    // ディレクトリにcd した状態
    with cd('hoge'):
        run('git clone https://github.com/')
        run('hoge')
    // pip installの前にworkonコマンドを実行
    with prefix('workon hoge'):
        run('pip install hoge1')
        run('pip install hoge1')

### ファイルの文字列の書き換え

    // 追加
    from fabric.contrib.fles import append
    append("DATABASE_NAME = 'hello.db'", "local_setting.py")
    // 置換
    from fabric.contrib.files import sed
    sed("local_settings.py", "^DEBUG = True$", "DEBUG = False")

### rsync

    from fabric.contrib import project
    
    remote_dir = 'hoge'
    local_dir = 'fuga'
    exclude = ['*.pyc', '*~', '*.swp']
    project.rsync_project(remote_dir, local_dir=local_dir, exclude=exclude)


### env

http://docs.fabfile.org/en/1.7/usage/env.html

    from fabric.api import env
    env.hosts = ['ec2-54-248-159-102.ap-northeast-1.compute.amazonaws.com']
    env.host = 'ec2-54-248-159-102.ap-northeast-1.compute.amazonaws.com'
    env.user = 'ec2-user'
    env.password = 'test'
    env.key_filename = [os.path.expanduser('~/.ssh/secret_key')

| 変数名 | デフォルト | 備考 |
|:-----------|:------------|:------------|
| env.hosts | [] | リモート接続の対象ホスト名(複数) |
| env.host | "" | リモート接続の対象ホスト名 |
| env.user | "" | リモート接続時のユーザ名 |
| env.password | "" | リモート接続時のパスワード |
| env.key_filename | "" | リモート接続時のssh鍵ファイル |

## role

    from fabric.api import env
    from fabric.decorators import roles
    
    def production(user='vagrant'):
        env.user = user
        env.roledefs.update({
            'webservers': ['host1', 'host2'],
            'toolservers': ['host3'],
            })
    
    def develop(user='vagrant'):
        env.user = user
        env.roledefs.update({
            'webservers': ['host4'],
            'toolservers': ['host2'],
            })
    
    @roles('webserver')
    def webserver_deploy
        ...
    
    # $ fab develop webserver_deploy とすれば、develop環境のWebサーバに対して対象のタスクが実行されます。

## shell_env

    from fabric.api import local, shell_env, run
    
    def envtest():
        with shell_env(HOGE='fuga'):
            local('env')
            run('env')


## 色を変える

    from fabric.colors import green, red
　　    print(red("red"))
        print(green("green"))

### 実行順序

    from fabric.api import run, env
    env.hosts = ['host1', 'host2']

    def taskA():
        run('ls')
    
    def taskB():
        run('whoami')
    // 実行順序
    taskA executed on host1
    taskA executed on host2
    taskB executed on host1
    taskB executed on host2

### ロール


    from fabric.api import env
    
    env.roledefs = {
        'web': ['www1', 'www2', 'www3'],
        'dns': ['ns1', 'ns2']
    }


### 引数


    def deploy(param):
        print param

    $ fab deploy:test