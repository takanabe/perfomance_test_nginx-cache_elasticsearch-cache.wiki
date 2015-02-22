# 調査


## Nginxのcache機能の調査

### backendの種類
cacheを保存するbackendはファイル形式(メモリは選択できない)．
また，ファイルのキーをメモリ(key_zone)に保存する

### cacheの設定
proxy_cache_pathディレクティブとそのパラメータで以下の様な設定が可能

* proxy_cache_path：キャッシュを保存する場所を指定
 * levels：キャッシュに使うサブディレクトリの階層数
 * keys_zone：キャッシュに使うゾーン名とメモリ容量の指定
 * inactive：指定した時間アクセスがないキャッシュを削除する
 * max_size：proxy_cache_pathで指定したディレクトリに保存するキャッシュの最大容量

### 設定例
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
### cache policy
* max_sizeで指定した容量よりキャッシュするデータが多くなった場合は，LRUの観点でキャッシュが削除される．
* key-zoneには1MBあたり8000のキーが格納できるとのこと
* inactiveパラメータでアクセスされていないデータのExpireが可能．デフォルトだと10分になっている．

参考：
* [proxy_cache_path](http://nginx.org/en/docs/http/ngx_http_proxy_module.html?&&&_ga=1.211199637.1826119159.1424187725#proxy_cache_path)
* [Nginx + WordPress proxy cache篇](http://blog.serverworks.co.jp/tech/2012/09/21/nginx-03/)

## elasticsearchのcache機能の調査