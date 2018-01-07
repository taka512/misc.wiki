# vim

## .vimrc

```
set encoding=utf-8
set shiftwidth=4
set tabstop=4
set expandtab
set shiftwidth=4
set softtabstop=0

hi Comment  ctermfg=LightYellow
hi Constant ctermfg=Red
hi Special  term=bold ctermfg=Magenta
hi PreProc  term=bold ctermfg=Magenta

filetype plugin indent on
```

## バイナリ編集

Hex Editor モードに移行

```
:%! xxd
```

Hex Editor モードから脱出

```
:%! xxd -r
```

## Vundle

vimのプラグイン管理機能

**公式git**

https://github.com/gmarik/Vundle.vim


**インストール**

```
$ mkdir ~/.vim
$ git clone https://github.com/gmarik/Vundle.vim.git ~/.vim/bundle/Vundle.vim
```

**設定**

~/.vimrcに以下をコピペ


```
set nocompatible              " be iMproved, required
filetype off                  " required

" set the runtime path to include Vundle and initialize
set rtp+=~/.vim/bundle/Vundle.vim
call vundle#begin()
" alternatively, pass a path where Vundle should install plugins
"call vundle#begin('~/some/path/here')

" let Vundle manage Vundle, required
Plugin 'gmarik/Vundle.vim'

" The following are examples of different formats supported.
" Keep Plugin commands between vundle#begin/end.
" plugin on GitHub repo


" All of your Plugins must be added before the following line
call vundle#end()            " required
filetype plugin indent on    " required
" To ignore plugin indent changes, instead use:
"filetype plugin on
"
" Brief help
" :PluginList       - lists configured plugins
" :PluginInstall    - installs plugins; append `!` to update or just :PluginUpdate
" :PluginSearch foo - searches for foo; append `!` to refresh local cache
" :PluginClean      - confirms removal of unused plugins; append `!` to auto-approve removal
"
" see :h vundle for more details or wiki for FAQ
" Put your non-Plugin stuff after this line
```

**プラグインインストール**

```
:PluginInstall
```
