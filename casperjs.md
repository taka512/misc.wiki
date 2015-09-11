# CasperJs

## nvm

nvmを利用すると、node.js のバージョンを切り替えることができる


### インストール

一般ユーザの実行で構わない

```
$ curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | sh

```

### コマンド

インストール可能なnode一覧

```
nvm ls-remote
```

nodeインストール

```
nvm install 0.11.14
```

nodeバージョン切り替え

```
nvm use 0.11.14
```

デフォルトのバージョン指定

```
nvm alias default v0.11.14
```

## npm

nodejsのパッケージマネージャ

### package.json

何をインストールするかの設定ファイル

初期作成

```
npm init
```

フォーマット」

```
{
  // プロジェクト名. 必須項目.
  "name": "hogehoge",
  // プロジェクト概要. npmとかで公開するなら書いた方がいいんじゃないでしょーか.
  "description": "hogehoge is piyopiyo.",
  // プロジェクトバージョン. 必須項目.
  "version": "0.0.1",
  // まんま. プロジェクトのホームページ.
  "homepage": "https://github.com/kokudori/xxx",
  // 作者情報. npmで公開する時は必須？
  "author": {
    "name": "kokudori",
    "email": "kokudori@めあど"
  },
  "repository": {
    // バージョン管理システムの情報. gitとか.
    "type": "git",
    // リポジトリのURL.
    "url": "git://github.com/kokudori/xxx.git"
  },
  "bugs": {
    // バグ報告の場所. GitHub使ってるならissuesページとか.
    "url": "https://github.com/kokudori/xxx/issues"
  },
  "licenses": [
    {
      // ライセンスタイプ. BSDとかMITとか.
      "type": "MIT",
      // ライセンス条文が書いてあるファイルのURL.
      "url": "https://github.com/kokudori/xxx/blob/master/LICENSE-MIT"
    }
  ],
  // 最初に読まれるファイル. エントリポイント.
  "main": "xxx.js",
  "engines": {
    // 依存するnodeのバージョン.
    "node": ">= 0.8.0"
  },
  // 各種 npm xxx で実行されるスクリプト. testとstartあたりがメジャーなのでそこあたりは書いたほうが良さ気？
  "scripts": {
    // npm testで実行される.
    "test": "nodeunit xxx.js"
  },
  // 開発版で依存してるライブラリ. テストで使うとかそんなやつ.
  // npm install でインストール or アップデートされる.
  "devDependencies": {
    // xxxのバージョン0.0.1に依存
    "xxx": "0.0.1",
    // yyyのバージョン0.0.2以上に依存
    "yyy": "~0.0.2"
  },
  // 本番版で依存してるライブラリ.
  "peerDependencies": {
    "xxx": "0.0.1"
  },
  // npmで公開する時とかで使われるキーワードというかタグというか.
  "keywords": [
    "hoge", "piyo"
  ]
}
```

インストールしたモジュールの情報をpackagejsonに追記

```
npm install --save-dev casperjs
```


## casperjs準備

casperjsをインストール


```
// casperjsをインストールしたpackage.json
$ vi package.json
{
  "name": "test",
  "version": "1.0.0",
  "description": "node package install test",
  "author": "taka512",
  "dependencies": {
    "casperjs": "^1.1.0-beta3"
  }
}
$ npm install

```

設定

```
# NODE_PATHはなくても良くてPHANTOMJS_EXECUTABLEでphantomjsのパスが通っていれば実行可能
export NODE_PATH=$HOME/node_modules
export PHANTOMJS_EXECUTABLE="$NODE_PATH/casperjs/node_modules/phantomjs/bin/phantomjs"
```

実行

```
$NODE_PATH/casperjs/bin/casperjs --version
```

## casperjs


```
var casper = require("casper").create();

// 送信する User-Agent ヘッダを普段使っているブラウザに合わせる
// 開発者ツールのコンソールに navigator.userAgent と打ち込むと出る
casper.userAgent("Mozilla/5.0 (Macintosh; Intel Mac OS X 10_9_2) AppleWebKit/537.74.9 (KHTML, like Gecko) Version/7.0.2 Safari/537.74.9");

// 指定した URL へ遷移する
casper.start("https://www.google.co.jp/search?q=%E3%81%99%E3%81%9A%E3%82%81&source=lnms&tbm=isch");

// ページが読み込まれたときに実行されるコールバック
casper.then(function() {
	// 画面のキャプチャを suzumekawaii.png というファイルに保存する
	casper.capture("suzumekawaii.png");
});

// 処理を開始する
casper.run();
```

### Formを指定

以下のフォームの例

```
form action="/contact" id="contact-form" enctype="multipart/form-data"
    input type="text" id="sub_id" name="subject"
```

**fill**

name属性を指定してフォームを埋める

http://casperjs.readthedocs.org/en/latest/modules/casper.html#fill

指定例

```
this.fill('form#contact-form', {
    'subject':    'I am watching you',
}, true);
```


**fillSelectors**

idとか他の属性も指定してフォームを埋める

http://casperjs.readthedocs.org/en/latest/modules/casper.html#fillselectors

```
this.fillSelectors('form#new_user', {
    'input#sub_id': 'hoge',
}, true);
```
