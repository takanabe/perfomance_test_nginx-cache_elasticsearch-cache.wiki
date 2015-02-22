# 調査
Nginxのキャッシュ機能を使った，Nginx + ElasticsearchとElasticsearchが独自に持つキャッシュ機能を使った場合のパフォーマンスを試験する．

## Nginxのcacheに期待すること
* application/jsonリクエストが飛んできた時にキーの順番に同一リクエストと判断して処理してくれること．
 * cacheされたコンテンツを返すルールは？(調査 #1)
* cacheのexpired timeを指定できる，またその時に破棄のルールはLRUが良い
 * cacheのexpired timeの設定方法は？ (調査 #2)
 * cacheの破棄のルールは？(調査 #3)
* 今回はcacheヒット率が多くないと推測できるので，cacheのバックエンドにはメモリではなくファイルを利用したい．
 * backendは選択できるのか？(調査 #4)

## Nginxのcache機能の調査
### 調査 #1：cacheされたコンテンツの利用ルール()
現在調査中．多分順番を自動的に変更するとかいう機能はNginxにはない．

### 調査 #2：cacheの設定
proxy_cache_pathディレクティブとそのパラメータで以下の様な設定が可能

* proxy_cache_path：キャッシュを保存する場所を指定
 * levels：キャッシュに使うサブディレクトリの階層数
 * keys_zone：キャッシュに使うゾーン名とメモリ容量の指定
  * key-zoneには1MBあたり8000のキーが格納できるとのこと
 * inactive：指定した時間アクセスがないキャッシュを削除する
 * max_size：proxy_cache_pathで指定したディレクトリに保存するキャッシュの最大容量

#### 設定例
```
http {

    proxy_cache_path /tmp levels=1 keys_zone=zone1:10m inactive=10m max_size=100m;

    location ~* <アプリケーションの URI> {

        proxy_cache zone1;
        proxy_cache_key $proxy_host$uri$args;
        proxy_cache_valid 10s;
    }
}
```


### 調査 #3：cache policy
* max_sizeで指定した容量よりキャッシュするデータが多くなった場合は，LRUの観点でキャッシュが削除される．
* inactiveパラメータでアクセスされていないデータのExpireが可能．デフォルトだと10分になっている．


### 調査 #4：backendの種類
cacheを保存するbackendはファイル形式．
また，ファイルのキーをメモリ(key_zone)に保存する


参考：
* [Nginx公式サイト：proxy_cache_pathについて](http://nginx.org/en/docs/http/ngx_http_proxy_module.html?&&&_ga=1.211199637.1826119159.1424187725#proxy_cache_path)
* [Nginx + WordPress proxy cache篇](http://blog.serverworks.co.jp/tech/2012/09/21/nginx-03/)
* [nginxでプロキシ&キャッシュサーバー](http://blog.chibiegg.net/2011/11/17_10_616.htm)
* [WordPressをNginxのProxy Cacheで高速化する](http://tactosh.com/2013/12/wordpress-nginx-proxy-cache/)


## Elasticsearchのcache機能の調査


## Elasticsearchのcacheに期待すること
Nginxとほとんど同じ．
* Elasticsearchのキャッシュ機能を有効にしたい
 * キャッシュ機能を有効にする方法は？
* application/jsonリクエストが飛んできた時にキーの順番に同一リクエストと判断して処理してくれること．
 * cacheされたコンテンツを返すルールは？(調査 #1)
* cacheのexpired timeを指定できる，またその時に破棄のルールはLRUが良い
 * cacheのexpired timeの設定方法は？ (調査 #2)
 * cacheの破棄のルールは？(調査 #3)
* 今回はcacheヒット率が多くないと推測できるので，cacheのバックエンドにはメモリではなくファイルを利用したい．
 * backendは選択できるのか？(調査 #4)


## Elasticsearchのcache機能の調査
### Elasticsearchのキャッシュ機能を有効にするには？
Elasticsearchにはキャッシュ機能が2つある．
1つは[field data cache](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules-fielddata.html),もう一つはfilter cache．

