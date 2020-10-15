**Nodejs**

http://nodejs.jp/

## インストール

```
brew install nodebrew

mkdir -p ~/.nodebrew/src

nodebrew ls-remote
nodebrew install-binary {version}
or
nodebrew install-binary latest
or
nodebrew install-binary stable
```

有効化

```
nodebrew ls
nodebrew use v14.13.1

export PATH=$HOME/.nodebrew/current/bin:$PATH
```

## Node で Promise

http://d.hatena.ne.jp/jovi0608/20140319/1395199285