# Django

## 設定

### インストール

     pip install Django

### プロジェクト作成

    django-admin.py startproject hoge

### アプリの作成

    python manage.py startapp hoge
    or
    django-admin.py startapp person

### db

    // 同期で実行されるSQLの確認
    python manage.py sql polls
    // DB定義の同期
    python manage.py syncdb

### 起動(server mode)

    // サーバモード
    python manage.py runserver host=0.0.0.0 port=8080
    // fastcgiモード
    python manage.py runfcgi method=threaded host=0.0.0.0 port=5019 --settings=settings


## プログラムメモ


### ルーティング


## admin設定

**プロジェクト作成**

    $ django-admin.py startproject myproject
    $ cd myproject/
    $ python manage.py startapp myapp

**settings.pyを修正**

    DATABASES = {
        'default': {
            'ENGINE': 'sqlite3',
            'NAME': './data.db',
    ・・・(略）・・・
    INSTALLED_APPS = (
    ・・・(略）・・・
        'django.contrib.admin',
        'myapp',
    )

**models.pyを修正**

    class Note(models.Model):
        author = models.CharField(max_length=30)
        text   = models.TextField()
        writed_at = models.DateTimeField()

**admin.pyを追加**

    from django.contrib import admin
    from models import Note
    
    class NoteOptions(admin.ModelAdmin):
        pass
    
    admin.site.register(Note,NoteOptions)

**ルーティング**

urls.pyを修正

    from django.contrib import admin
    admin.autodiscover()
    ・・・(略)・・・
        url(r'^admin/', include(admin.site.urls)),


**データベースと同期**

    python manage.py syncdb

**後からユーザを作りたい場合**

    python manage.py createsuperuser 