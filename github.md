githubについてあれこれ

## initial

### 鍵作る

```
ssh-keygen -t ed25519 -C "xxxx@gmail.com"
```

### githubに鍵の登録

- ログインしてアカウントの「setting」 -> 「SSH keys」に「~/.ssh/id_rsa.pub」の内容を登録

### ローカルのアカウント設定

```
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
```

## 操作

### コミットをまとめる

```
git rebase -i HEAD~X
```

### コミットを取り消す

```
git reset --soft HEAD@{X}
```


## link

- [git-split-diffs](https://github.com/banga/git-split-diffs)
- [Pull Request Labeler](https://dev.classmethod.jp/articles/github-actions-pull-request-labeler/)
- [Automatically generated release notes](https://www.mizdra.net/entry/2022/07/08/181825)

## 開発フロー

- [Git-flow とデプロイ](https://bufferings.hatenablog.com/entry/2022/04/08/011145)