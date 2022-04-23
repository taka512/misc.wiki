## initial

### 鍵作る

```
ssh-keygen -t rsa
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


# git-split-diffs

https://github.com/banga/git-split-diffs

# 開発フロー

- [Git-flow とデプロイ](https://bufferings.hatenablog.com/entry/2022/04/08/011145)