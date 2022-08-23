# phpについてあれこれ


* php rightway
  * http://ja.phptherightway.com/#welcome


## PHP doc

### 文字列

```
/** @var string[] */
```

### 配列

```
/** @var array<string, string|int> */
```

```
  /**
   * Human constructor.
   *
   * @param array{
   *   name: string,
   *   age: int,
   *   address?: string
   * } $property
   *
   * @return DateTimeImmutable
   */
   */
```

```
/**
 * @property \Illuminate\Database\Eloquent\Collection<Book> $books
 */
```