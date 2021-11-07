# tmux

## initial

### install

```
brew install tmux
```

### setup config

```
$ vi ~/.tmux.conf
set-option -g default-terminal "screen-256color"
set-option -g mouse on
```

### zsh

```
$ vi ~/.zshrc
if [[ ! -n $TMUX ]]; then
  tmux new-session
fi
```


## session

| コマンド | |
| --- | --- |
| tmux | セッションを起動 | 
| tmux new -s 名前 | 名前付きセッションを起動 |
| exit | セッションを終了 |
| Ctrl-b d | セッションを一時的に中断してメインに戻る (Detach) | 
| tmux a | 中断していた直前のセッションに戻る (Attach) |
| tmux a -t 名前 | 中断していた名前付きセッションに戻る |
| Ctrl-b s | セッションの一覧を表示 | 
| tmux ls | セッションの一覧を表示 | 
| tmux kill-session -t 名前 | 指定したセッションを終了 | 
| tmux kill-server | tmux全体を終了 |

## window

