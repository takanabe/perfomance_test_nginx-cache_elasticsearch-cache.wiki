# Elasticserachのcacheを無効にする設定
`[browser]<--->[nginx(rproxy)]<--->[Elasticsearch]`な構成の時にElasticsearchのキャッシュ機能を切る．
## elasticsearch.ymlの設定
```
index.cache.filter.type: none
indices.fielddata.cache.size: zero
index.cache.field.max_size: 1000
```
## 

# Elasticsearchのcacheを有効にする設定
`[browser]<--->[Elasticsearch]`な構成の時にElasticsearchのキャッシュ機能を有効にする．

## elasticsearch.ymlの設定

# メモ
公式ドキュメントにない情報があるのでStackoverflowやメーリングリストも参考にした．

# 参考
* [How to turn off caching when testing Elastic Search](https://stackoverflow.com/questions/25212911/how-to-turn-off-caching-when-testing-elastic-search)
* [Elasticsearchメーリングリスト：Disable cache?](https://groups.google.com/forum/?fromgroups#!searchin/elasticsearch/disable$20cache/elasticsearch/yZqpK2xCNxo/BkvFVIo0mzsJ)
* [Elasticserach公式：field data](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index-modules-fielddata.html)