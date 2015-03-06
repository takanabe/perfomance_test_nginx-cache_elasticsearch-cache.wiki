# 調査概要
Nginxのキャッシュ機能を使った，Nginx + Elasticsearch構成とElasticsearchが独自に持つキャッシュ機能を使った構成，2つの構成のパフォーマンスを測定したい．Nginx，Elasticsearchのcache機能周りの調査を行い，負荷試験を行う．




# cache機能の調査結果
## Nginx
* jsonリクエストを投げた時にキーの順番を考慮したキャッシュ機能を提供しているかは不明．多分考慮しない
* cacheのexpired timeはデフォルトで10分
* cacheの破棄はLRUに準ずる
* backendはファイルのみ(cacheのキーはメモリに保存)

## Elasticsearch
* filter cacheとfield data cacheの2つのcache機能がデフォルトでオン．
* filter cacheのexpired timeは設定できるらしい．(公式ドキュメントに情報なし)
* filter cacheのcacheの破棄はLRUに準ずる
* field data cacheのexpired timeはデフォルトで設定されていない．
* field data cacheのcacheの破棄のポリシーに関する記述はなし
* backendはメモリのみ

# 負荷試験結果
## テスト1
テスト1の設定と実施方法は[こちら](https://github.com/takanabe/perfomance_test_nginx-cache_elasticsearch-cache/wiki/%E3%83%86%E3%82%B9%E3%83%88%E3%82%B1%E3%83%BC%E3%82%B91)

![comparizon_cache_performance_Nginx_Elasticsearch1](https://github.com/takanabe/perfomance_test_nginx-cache_elasticsearch-cache/wiki/images/perfomance_tests_result.png)

# 残課題

* 下記の2,3が同一リクエストだとみなされてしまっている
* パスが全く一緒でリクエストボディのみ異なるケースは今の設定だと同一のものとして判断されてしまう．
_search -d みたいなケースだと全て同じコンテンツが返ってしまう．

1. ドキュメントの登録
   ```
# 実行結果
➤  curl -XPOST 'ec2-54-65-81-4.ap-northeast-1.compute.amazonaws.com/twitter/tweet?routing=kimchy' -d '{
    "user" : "kimchy",
    "postDate" : "2009-11-15T14:12:12",
    "message" : "trying out Elasticsearch"
}'
{"_index":"twitter","_type":"tweet","_id":"eJQbDMJySxWASGTnocU5yA","_version":1,"created":true}%

# キャッシュの生成
なし
  ```
1. 検索をする1

```
➤  curl -XGET 'ec2-54-65-81-4.ap-northeast-1.compute.amazonaws.com/twitter/tweet/_search' -d '{
   "query" : {
       "term" : {

           "user" : "kimchy"
       }
   }
}' -v

## 結果
* Adding handle: conn: 0x7fa69a001a00
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x7fa69a001a00) send_pipe: 1, recv_pipe: 0
* About to connect() to ec2-54-65-81-4.ap-northeast-1.compute.amazonaws.com port 80 (#0)
*   Trying 54.65.81.4...
* Connected to ec2-54-65-81-4.ap-northeast-1.compute.amazonaws.com (54.65.81.4) port 80 (#0)
> GET /twitter/tweet/_search HTTP/1.1
> User-Agent: curl/7.30.0
> Host: ec2-54-65-81-4.ap-northeast-1.compute.amazonaws.com
> Accept: */*
> Content-Length: 81
> Content-Type: application/x-www-form-urlencoded
>
* upload completely sent off: 81 out of 81 bytes
< HTTP/1.1 200 OK
* Server nginx/1.6.2 is not blacklisted
< Server: nginx/1.6.2
< Date: Sun, 01 Mar 2015 10:52:31 GMT
< Content-Type: application/json; charset=UTF-8
< Content-Length: 522
< Connection: keep-alive
< X-Cache-Status: MISS
<
{"took":2,"timed_out":false,"_shards":{"total":5,"successful":5,"failed":0},"hits":{"total":2,"max_score":1.0,"hits":[{"_index":"twitter","_type":"tweet","_id":"eJQbDMJySxWASGTnocU5yA","_score":1.0,"_source":{
    "user" : "kimchy",
    "postDate" : "2009-11-15T14:12:12",
    "message" : "trying out Elasticsearch"
}},{"_index":"twitter","_type":"tweet","_id":"0R_KdBZ2Q2mQ3YAz3z81og","_score":1.0,"_source":{
    "user" : "kimchy",
    "postDate" : "2009-11-15T14:12:12",
    "message" : "trying out Elasticsearch"
* Connection #0 to host ec2-54-65-81-4.ap-northeast-1.compute.amazonaws.com left intact
}}]}}%
```
1. 検索する2

  ```
➤  curl -XGET 'ec2-54-65-81-4.ap-northeast-1.compute.amazonaws.com/twitter/tweet/_search' -d '{
   "query" : {
       "term" : {
           "message" : "in",
       }
   }
}' -v
* Adding handle: conn: 0x7fc0aa800000
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x7fc0aa800000) send_pipe: 1, recv_pipe: 0
* About to connect() to ec2-54-65-81-4.ap-northeast-1.compute.amazonaws.com port 80 (#0)
*   Trying 54.65.81.4...
* Connected to ec2-54-65-81-4.ap-northeast-1.compute.amazonaws.com (54.65.81.4) port 80 (#0)
> GET /twitter/tweet/_search HTTP/1.1
> User-Agent: curl/7.30.0
> Host: ec2-54-65-81-4.ap-northeast-1.compute.amazonaws.com
> Accept: */*
> Content-Length: 80
> Content-Type: application/x-www-form-urlencoded
>
* upload completely sent off: 80 out of 80 bytes
< HTTP/1.1 200 OK
* Server nginx/1.6.2 is not blacklisted
< Server: nginx/1.6.2
< Date: Sun, 01 Mar 2015 10:55:37 GMT
< Content-Type: application/json; charset=UTF-8
< Content-Length: 522
< Connection: keep-alive
< X-Cache-Status: HIT
<
{"took":2,"timed_out":false,"_shards":{"total":5,"successful":5,"failed":0},"hits":{"total":2,"max_score":1.0,"hits":[{"_index":"twitter","_type":"tweet","_id":"eJQbDMJySxWASGTnocU5yA","_score":1.0,"_source":{
    "user" : "kimchy",
    "postDate" : "2009-11-15T14:12:12",
    "message" : "trying out Elasticsearch"
}},{"_index":"twitter","_type":"tweet","_id":"0R_KdBZ2Q2mQ3YAz3z81og","_score":1.0,"_source":{
    "user" : "kimchy",
    "postDate" : "2009-11-15T14:12:12",
    "message" : "trying out Elasticsearch"
* Connection #0 to host ec2-54-65-81-4.ap-northeast-1.compute.amazonaws.com left intact
}}]}}%
  ```