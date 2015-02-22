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
### キャッシュ機能を有効にするには？
デフォルトでcache機能がオンになっている．Elasticsearchにはキャッシュ機能が2つある．

field data cacheは有効なのか？

#### filter cache
filter cacheはフィルタの機能の1つ．フィルタで引っかかったリクエストをキャッシュする．
##### 特徴
* _cacheパラメータをつけることでキャッシュの制御ができる．いくつかのfilterは_cacheパラメータが存在しない．
* _cacheパラメータが存在しないfilterは常にキャッシュされるfilter.
* exists、missing、range、term、termsフィルタはデフォルトでキャッシュされるがキャッシュをオフにすることも可能
* filter cacheのexpired timeに関する記述は公式ドキュメントにない
 *[ここ](http://elasticsearch-users.115913.n3.nabble.com/Filter-Cache-Expire-td4042154.html)によると設定できるらしい．

##### filter cacheの実装方式
filter cacheの実装方式はいくつか有り，それによりキャッシュ破棄のポリシが決まる

* node filter cache
 * デフォルトの実装方式　
 * LRU方式でキャッシュを破棄．
 * All shards present on a node share a single node cache 
 * filter cacheのサイズは`indices.cache.filter.size`で指定

* index filter cacheは以下の理由で非推奨(今は関係ないけどノードが増えた時に影響があるので非採用)
 * Generally, not recommended for use since its memory usage depends on which shards are allocated on each node and its hard to predict it




#### field data cache
* field data cacheは大量のメモリが必要なcache形式(メモリのヒープ領域を利用)
 * 1つは[field data cache](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules-fielddata.html)
 * 最大サイズは30%もしくは12GB
expired timeは指定できる

#### shard query cache
[shard query cache](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules-shard-query-cache.html)はベータ版なので考慮しない．

### 調査 #3：cache policy


* node filter cache(filter cacheのデフォルト)はキャッシュがいっぱいになった時点でLRU方式で破棄
* 
### 調査 #4：backendの種類
Elasctisearchのキャッシュのbackendはメモリのみ


elasticsearchのキャッシュ周りの文章読んだほうがいい！英語だけど頑張れ！！
↓getでリクエストボディを送信するelasticsearchちゃん
https://stackoverflow.com/questions/14339696/elasticsearch-post-with-json-search-body-vs-get-with-json-in-url


* デフォルトのフィルタキャッシュの実装はnode typeを利用する．
* キャッシュが一杯になった時のエビクションポリシーはLRUBは
* he setting that allows one to control the memory size for the filter cache is indices.cache.filter.size, which defaults to 10%
* indices.cache.filter.size can accept either a percentage value, like 30%, or an exact value, like 512mb

### 参考
#### filter cacheについて
* [Elasticsearch公式ドキュメント filter cache](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules-cache.html)
* [Elasticsearch公式ドキュメント all about caching](http://www.elasticsearch.org/guide/en/elasticsearch/guide/current/filter-caching.html)
* [ElasticSearch Cache Usage](http://blog.sematext.com/2012/05/17/elasticsearch-cache-usage/)

#### field data cache
* [Elasticsearch公式ドキュメント field data cache](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules-fielddata.html)
* [ElasticSearch Field Data Cache Sizes](https://www.churchoffoxx.net/index.php/blog/elasticsearch-field-data-cache-sizes/)