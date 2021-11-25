# jq

## initial

```
brew install jq
```

## 特定要素の取得

```
cat tmp.json | jq '.total_count'
```

## 配列の展開

https://dev.classmethod.jp/articles/road-to-jq-master-apprentice/

```
cat tmp.json | jq '.[]'
```


## ソート

「-」をつけると降順にソート

```
cat tmp.json | jq 'sort_by(.company_id,-.warehouse_base_id)'
```

## ダブルクォートを取り除く

-rオプション を利用すると、ダブルクォートが取り除かれます。

```
$ cat tmp.json | jq -r '.name'
```

## mapで新しい配列を生成

```
$ cat tmp.json | jq -r 'map({ name: .name, owner_id: .owner.id })'
```

## 絞り込み


```
items配列 から size の値が 25 より大きい要素を抽出
$ cat tmp.json | jq 'map(select( .size > 25 ))'
items配列 から owner.type の値が Organization である要素を抽出
$ cat tmp.json | jq 'map(select( .owner.type == "Organization" ))'
```

## ファイル出力

```
cat tmp.json  |jq -r '.[] | [.size,.cnt] | @csv'
cat tmp.json  |jq -r '.[] | [.size,.cnt] | @tsv'
```