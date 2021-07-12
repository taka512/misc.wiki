# MySQL indexのメモ

## テーブルに対するindexのサイズ

```sql
SELECT TABLE_NAME, TABLE_ROWS, DATA_LENGTH, INDEX_LENGTH 
  FROM information_schema.tables WHERE TABLE_NAME = 'テーブル名';
```