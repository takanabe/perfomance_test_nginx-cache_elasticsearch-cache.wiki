# GETリクエストを投げた時のレスポンス
```
➤  curl -XGET 'ec2-54-65-81-4.ap-northeast-1.compute.amazonaws.com/twitter/users/taro?pretty=true' -v
* Adding handle: conn: 0x7f9e82003000
* Adding handle: send: 0
* Adding handle: recv: 0
* Curl_addHandleToPipeline: length: 1
* - Conn 0 (0x7f9e82003000) send_pipe: 1, recv_pipe: 0
* About to connect() to ec2-54-65-81-4.ap-northeast-1.compute.amazonaws.com port 80 (#0)
*   Trying 54.65.81.4...
* Connected to ec2-54-65-81-4.ap-northeast-1.compute.amazonaws.com (54.65.81.4) port 80 (#0)
> GET /twitter/users/taro?pretty=true HTTP/1.1
> User-Agent: curl/7.30.0
> Host: ec2-54-65-81-4.ap-northeast-1.compute.amazonaws.com
> Accept: */*
>
< HTTP/1.1 200 OK
* Server nginx/1.6.2 is not blacklisted
< Server: nginx/1.6.2
< Date: Sun, 01 Mar 2015 10:18:03 GMT
< Content-Type: application/json; charset=UTF-8
< Content-Length: 144
< Connection: keep-alive
< X-Cache-Status: HIT
<
{
  "_index" : "twitter",
  "_type" : "users",
  "_id" : "taro",
  "_version" : 1,
  "found" : true,
  "_source": { "name": "山田 太郎" }
}
* Connection #0 to host ec2-54-65-81-4.ap-northeast-1.compute.amazonaws.com left intact
```


# GETリクエスト(リクエストボディあり)を投げた時のレスポンス
search apiを使ったドキュメントの検索はGETでもリクエストボディを伴うことが有る．
* http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/search.html
* https://medium.com/hello-elasticsearch/elasticsearch-api-83760ce1424b