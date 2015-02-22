# 調査
Nginxのキャッシュ機能を使った，Nginx + Elasticsearch構成とElasticsearchが独自に持つキャッシュ機能を使った構成，2つの構成のパフォーマンスを試験する．







## Elasticsearchのcacheに期待すること
Nginxとほとんど同じ．
* Elasticsearchのキャッシュ機能を有効にしたい
 * キャッシュ機能を有効にする方法は？(調査 #1)
* cacheのexpired timeを指定できる，またその時に破棄のルールはLRUが良い
 * cacheのexpired timeの設定方法は？ (調査 #2)
 * cacheの破棄のルールは？(調査 #3)
* 今回はcacheヒット率が多くないと推測できるので，cacheのバックエンドにはメモリではなくファイルを利用したい．
 * backendは選択できるのか？(調査 #4)


## Elasticsearchのcache機能の調査
参考：
#### filter cacheについて
* [Elasticsearch公式ドキュメント filter cache](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules-cache.html)
* [Elasticsearch公式ドキュメント all about caching](http://www.elasticsearch.org/guide/en/elasticsearch/guide/current/filter-caching.html)
* [ElasticSearch Cache Usage](http://blog.sematext.com/2012/05/17/elasticsearch-cache-usage/)

#### field data cache
* [Elasticsearch公式ドキュメント field data cache](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules-fielddata.html)
* [ElasticSearch Field Data Cache Sizes](https://www.churchoffoxx.net/index.php/blog/elasticsearch-field-data-cache-sizes/)

### 調査 #1：キャッシュ機能を有効にするには？
Elasticsearchにはキャッシュ機能が2つあり，両方共デフォルトでcache機能がオンになっている．

#### filter cache
[filter cache](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules-cache.html)はフィルタの機能の1つ．フィルタで引っかかったリクエストをキャッシュする．
##### 特徴
* _cacheパラメータをつけることでキャッシュの制御ができる．いくつかのfilterは_cacheパラメータが存在しない(_cacheパラメータが存在しないfilterは常にキャッシュされるfilter).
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
[field data cache](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules-fielddata.html)は大量のメモリが必要なcache形式
* indices.fielddata.cache.sizeでキャッシュできる容量を指定．デフォルトでは無制限．
* expired timeの指定はindices.fielddata.cache.expireで行う．デフォルトではexpire無し．
* tuningのヒントが[ここ](https://evertrue.github.io/blog/2014/11/16/3-performance-tuning-tips-for-elasticsearch/)にある


#### shard query cache
[shard query cache](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules-shard-query-cache.html)はベータ版なので考慮しない．

### 調査 #2,3：cache policy
デフォルトのnode filter cache実装ではLRU方式でキャッシュを破棄．
expired timeに関する記述は公式ドキュメントにない．


### 調査 #4：backendの種類
Elasctisearchのキャッシュのbackendはメモリのみ.従って，多くのコンテンツをキャッシュするのには向かない．

