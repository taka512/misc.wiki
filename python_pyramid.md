# pyramid

## 概要

pythonのマイクロフレームワークであるpyramidについて記す


## 1. インストール

    easy_install pyramid
    pip install waitress

※waitressはインストールしとかないとアプリの起動で落ちる

### 簡単な起動例

    $ vi index.py
    from wsgiref.simple_server import make_server
    from pyramid.config import Configurator
    from pyramid.response import Response
    
    def hello_world(request):
        return Response('Hello %(name)s!' % request.matchdict)
    
    if __name__ == '__main__':
        config = Configurator()
        config.add_route('hello', '/hello/{name}')
        config.add_view(hello_world, route_name='hello')
        app = config.make_wsgi_app()
        server = make_server('0.0.0.0', 8080, app)
        server.serve_forever()
    $ python index.py

## 2. pyramidのコマンド
| コマンド | 動作 |
|:-----------|:------------|
| pcreate | scaffolding. 雛形の作成(アプリケーション開発の土台を作ります。) |
| pserve | serverを起動 |
| pshell | プロジェクトの環境でインタラクティブシェル起動 |
| proutes |view関数のバインドの一覧表示 |

### pcreate

スカフォールド可能なテーマ的なものの一覧

    $ pcreate --list-templates

スカフォールドする

    $ pcreate -t starter hello

環境準備

    $ python setup.py develop

起動

    $ pserve development.ini



### proutes

ルートを見る

    $ proutes development.ini