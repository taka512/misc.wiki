# MySQL indexのメモ

## テーブルに対するindexのサイズ算出

```sql
SELECT TABLE_NAME, TABLE_ROWS, DATA_LENGTH, INDEX_LENGTH 
  FROM information_schema.tables WHERE TABLE_NAME = 'テーブル名';
```

## 基本的な事

### 単体のindexは複数は使わない
### 複合indexは順序が大事
### ユニークキーの長さは制限がある


## オプティマイザ戦略

