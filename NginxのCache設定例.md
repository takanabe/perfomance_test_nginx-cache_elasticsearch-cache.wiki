# site-enabled/defaultの設定例

```
http{
  proxy_cache_path /tmp/nginx_cache levels=1:2 keys_zone=my-key:8m max_size=50m inactive=120m;

  server {
    server_name ec2-WW-XX-YY-ZZ-.ap-northeast-1.compute.amazonaws.com;

    location / {
      proxy_pass http://127.0.0.1:9200;
      proxy_cache my-key;
      proxy_cache_key $host$uri$is_args$args;
      proxy_cache_valid 1h;
      client_max_body_size 8M;
      add_header X-Cache-Status $upstream_cache_status;
    }
  }
}
```
## ディレクティブの説明
* [proxy_cache_path](http://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_cache_path)

>Sets the path and other parameters of a cache. Cache data are stored in files. The file name in a cache is a result of applying the MD5 function to the cache key. The levels parameter defines hierarchy levels of a cache. For example, in the following configuration

```
# example
proxy_cache_path /data/nginx/cache levels=1:2 keys_zone=one:10m;
```

* [proxy_cache](http://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_cache)

>Defines a shared memory zone used for caching. The same zone can be used in several places. Parameter value can contain variables (1.7.9). The off parameter disables caching inherited from the previous configuration level.

```
# example
proxy_cache one 
```

* [proxy_cache_key](http://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_cache_key)

>Defines a key for caching, for example
```
proxy_cache_key "$host$request_uri $cookie_user";
```
>By default, the directive’s value is close to the string

```
proxy_cache_key $scheme$proxy_host$uri$is_args$args;
```

* [proxy_pass](http://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass)

>Sets the protocol and address of a proxied server and an optional URI to which a location should be mapped. As a protocol, “http” or “https” can be specified. The address can be specified as a domain name or IP address, and an optional port:

```
# example
proxy_pass http://localhost:8000/uri/;
```


* [proxy_cache_valid](http://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_cache_valid)

>Sets caching time for different response codes. For example, the following directives

```
#example
proxy_cache_valid 200 302 10m;
proxy_cache_valid 404      1m;
```
>set 10 minutes of caching for responses with codes 200 and 302 and 1 minute for responses with code 404.

>If only caching time is specified

```
proxy_cache_valid 5m;
```
* [client_max_body_size](http://nginx.org/en/docs/http/ngx_http_core_module.html#client_max_body_size)

>Sets the maximum allowed size of the client request body, specified in the “Content-Length” request header field. If the size in a request exceeds the configured value, the 413 (Request Entity Too Large) error is returned to the client. Please be aware that browsers cannot correctly display this error. Setting size to 0 disables checking of client request body size.

* [add_header](http://nginx.org/en/docs/http/ngx_http_headers_module.html#add_header)

cacheが有効になっているか確認するために利用．有効なら`X-Cache-Status: HIT`，期限切れなら`X-Cache-Status: EXPIRED`，cacheが利用されていないなら`X-Cache-Status: MISS`が得られる．
>Adds the specified field to a response header provided that the response code equals 200, 201, 204, 206, 301, 302, 303, 304, or 307. A value can contain variables.

>There could be several add_header directives. These directives are inherited from the previous level if and only if there are no add_header directives defined on the current level.

>If the always parameter is specified (1.7.5), the header field will be added regardless of the response code.

### 参考
* [Nginx公式：Module ngx_http_core_module](http://nginx.org/en/docs/http/ngx_http_core_module.html#client_max_body_size)
* [Nginx公式：Module ngx_http_proxy_module](http://nginx.org/en/docs/http/ngx_http_proxy_module.html)
* [Nginx公式：Module ngx_http_headers_module](http://nginx.org/en/docs/http/ngx_http_headers_module.html)
* [nginxのキャッシュが効かなくてハマりかけた](http://zafiel.wingall.com/archives/6642)