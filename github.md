# 鍵作る

```
ssh-keygen -t rsa
```

# 設定

```
$ git config --global user.name "John Doe"
$ git config --global user.email johndoe@example.com
```

# コミットをまとめる

```
git rebase -i HEAD~X
```

# コミットを取り消す

```
git reset --soft HEAD@{X}
```


# git-split-diffs

https://github.com/banga/git-split-diffs