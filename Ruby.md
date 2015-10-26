# Ruby


## 1. rbenv

### インストール

**rubybuild**
 
    $ git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
    $ cd ~/.rbenv/plugins/ruby-build
    $ sudo ./install.sh

**rbenvインストール**

    $ git clone git://github.com/sstephenson/rbenv.git ~/.rbenv

**bashrcに設定**

    // vi .bashrc
    $ export PATH="$HOME/.rbenv/bin:$PATH"
    $ eval "$(rbenv init -)"

### 使い方

**インストール可能なruby一覧**

    $ rbenv install -l

**rubyインストール**

    $ rbenv install 2.0.0-rc2
    // インストールしたrubyやgemのパスを通す
    $ rbenv rehash

**installしたrub一覧y**

    rbenv versions

**切り替え**

    $ rbenv global 1.9.3-p327
    // システムのデフォルトrubyに戻す
    $ rbenv global system

## gem

インストール

    gem install パッケージ


バージョン検索

    gem search -r パッケージ

アップデート

    gem update パッケージ

インストールリスト

    gem list パッケージ

消去（最新バージョンは残る）

    gem cleanup パッケージ

アンインストール

    gem uninstall パッケージ
