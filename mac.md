macの細々としたtipsや設定のめも

## 初期設定

HPに行ってブラウザからダウンロードしてインストール

- chromeインストール
- dockerインストール
- dropboxインストール
- slack(アプリストア)のインストール
- terminalの設定
- copilot(アプリストア)のインストール

### zshrcの設定

```
vi ~/.zshrc
export PROMPT='%n$ '
export PATH=/opt/homebrew/bin:$PATH
```

### brewを設定

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### ghosttyを設定

```
brew install --cask ghostty
## fontのインストール
brew install --cask font-blex-mono-nerd-font
```

設定例

```
font-family = BlexMono Nerd Font Mono
font-size = 16
# 行間を少し広げてモダンにする
adjust-cell-height = 10%

foreground = #33ff33

# 背景を透過
background-opacity = 0.40
# ブラー（すりガラス効果）
background-blur-radius = 15
# テキストとウィンドウの間に良い感じのスペースを入れます
window-padding-x = 10
window-padding-y = 10
window-padding-balance = true

# タイトルバーを透明にしてスッキリさせる
macos-titlebar-style = transparent
# フルスクリーン時にMac標準の挙動にする
macos-window-shadow = true
# 入力中はマウスカーソルを隠す
mouse-hide-while-typing = true

# 選択しただけでクリップボードにコピー
copy-on-select = true
# クリップボードの読み書きを許可
clipboard-read = allow
clipboard-write = allow

#  Cmd+Enter で「下に」分割
keybind = cmd+enter=new_split:down
# Cmd+Shift+Enter で「右に」分割
keybind = cmd+shift+enter=new_split:right
# Cmd + 矢印キー で分割した画面を「移動」
keybind = cmd+left=goto_split:left
keybind = cmd+right=goto_split:right
keybind = cmd+up=goto_split:top
keybind = cmd+down=goto_split:bottom
# Cmd + Shift + 矢印キー でサイズを「調整」
keybind = cmd+shift+left=resize_split:left,20
keybind = cmd+shift+right=resize_split:right,20
keybind = cmd+shift+up=resize_split:up,20
keybind = cmd+shift+down=resize_split:down,20

# Cmd + W で現在の「ペイン（分割）」を閉じる
keybind = cmd+w=close_surface
```

### agを設定

```
brew install ag
```

### jqインストール

初期設定は[ここ参照](https://github.com/taka512/memo/wiki/jq#initial)

### ghコマンドインストール

```
brew install gh
gh auth login
```

### nkfインストール

```
brew install nkf
```

### wgetインストール

```
brew install wget
```

### tmux

初期設定は[ここ参照](https://github.com/taka512/memo/wiki/tmux#initial)

### vim

初期設定は[ここ参照](https://github.com/taka512/memo/wiki/vim#initial)

### uvインストール

```
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### mysql-clientインストール

```
$ brew install mysql-client
「.zshrc」のPATHに「/opt/homebrew/opt/mysql-client/bin」を追加
```

### gcloudのインストール

```
brew install --cask gcloud-cli
```


### nodejsのインストール

```
$ brew install anyenv
$ anyenv init
「.zshrc」に「eval "$(anyenv init -)"」とPATHに「$HOME/.anyenv/bin」を追加
$ anyenv install --init
$ anyenv install nodenv
$ nodenv install -l
$ nodenv install {バージョン番号}
$ nodenv global {バージョン番号}
```

### VisualStudioCodeのインストール&設定

- ダウンロードしたzipを解凍して「アプリケーション」フォルダに移動
- 初期設定は[ここ参照](https://github.com/taka512/memo/wiki/vsc#initial)を参照

### githubの初期設定

- 初期設定は[ここ参照](https://github.com/taka512/memo/wiki/github#initial)

### aws初期設定

- 初期設定は[ここ参照](https://github.com/taka512/memo/wiki/aws#initial)

## 操作

### スクショ

**全画面**

「shift + command (⌘) + 3」

**一部**

「shift + command (⌘) + 4」

**動画**

1. 「その他」→Quicktime
2. 「ファイル」→新規画面収録
3. 「Command + Control + esc」で録画終了
4. 保存
5. Giftedでgifに変換

https://itunes.apple.com/jp/app/gifted/id771955779?mt=12

**copilot起動**

option + space