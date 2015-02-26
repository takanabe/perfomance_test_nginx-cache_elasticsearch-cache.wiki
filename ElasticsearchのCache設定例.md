# Elasticserachのcacheを無効にする設定
`[browser]<--->[nginx(rproxy)]<--->[Elasticsearch]`な構成の時にElasticsearchのキャッシュ機能を切る．
## elasticsearch.ymlの設定
```
index.cache.filter.type: none
indices.fielddata.cache.size: zero
```
## 

# Elasticsearchのcacheを有効にする設定
`[browser]<--->[Elasticsearch]`な構成の時にElasticsearchのキャッシュ機能を有効にする．

## elasticsearch.ymlの設定

# 参考
https://stackoverflow.com/questions/25212911/how-to-turn-off-caching-when-testing-elastic-search