# Laravel

## インストール


```
$ composer.phar create-project laravel/laravel laravel --prefer-dist
$ chmod -R 777 laravel/app/storage/
```

## 設定

```
$ vi app/config/app.php
     'debug' => true,
```


## twig連携

```
$ cd laravel
$ vi composer.json
{
    "require": {
        "rcrowe/twigbridge": "0.6.*"
    }
}
$ composer.phar update
```

設定追加

```
$ vi app/config/app.php
// add providers list
'TwigBridge\ServiceProvider'
// add aliases list
'Twig' => 'TwigBridge\Facade\Twig',
```

view追加

```
vi app/views/test.php
test {{ test }}

```

controller追加

```
Route::get('test', function()
{
    return Twig::render('test', array('test' => 'hoge'));
});
```


## 

v
