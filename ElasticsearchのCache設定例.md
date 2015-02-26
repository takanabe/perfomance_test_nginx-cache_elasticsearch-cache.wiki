# Elasticserachのcacheを無効にする設定
`[browser]<--->[nginx(rproxy)]<--->[Elasticsearch]`な構成の時にElasticsearchのキャッシュ機能を切る．
## elasticsearch.ymlの設定
```
index.cache.filter.type: none
indices.fielddata.cache.size: zero
```
* `index.cache.filter.type: none`はfilter cache機能を無効にする設定
* `indices.fielddata.cache.size: zero`はfield data cacheの容量を0にする設定(多分これでキャッシュできなくなる)

## 

# Elasticsearchのcacheを有効にする設定
`[browser]<--->[Elasticsearch]`な構成の時にElasticsearchのキャッシュ機能を有効にする．

## elasticsearch.ymlの設定
```
indices.fielddata.cache.size: 10%
indices.fielddata.cache.expire: 120m 
```
* `indices.fielddata.cache.size: 10%`は総メモリに対して何%をfield data cacheに利用するか
* `indices.fielddata.cache.expire: 120m`はcacheが有効な時間を120分に設定
 

# メモ
公式ドキュメントにない情報があるのでStackoverflowやメーリングリストも参考にした．  
fielddata cacheの容量とexpireの時間に根拠なし．

# 参考
* [How to turn off caching when testing Elastic Search](https://stackoverflow.com/questions/25212911/how-to-turn-off-caching-when-testing-elastic-search)
* [Elasticsearchメーリングリスト：Disable cache?](https://groups.google.com/forum/?fromgroups#!searchin/elasticsearch/disable$20cache/elasticsearch/yZqpK2xCNxo/BkvFVIo0mzsJ)
* [Elasticserach公式：field data](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules-fielddata.html)