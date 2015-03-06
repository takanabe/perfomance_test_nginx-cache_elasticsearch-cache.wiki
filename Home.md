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
## テストケース1
テスト1の設定と実施方法は[こちら](https://github.com/takanabe/perfomance_test_nginx-cache_elasticsearch-cache/wiki/%E3%83%86%E3%82%B9%E3%83%88%E3%82%B1%E3%83%BC%E3%82%B91)

![comparizon_cache_performance_Nginx_Elasticsearch1](https://github.com/takanabe/perfomance_test_nginx-cache_elasticsearch-cache/wiki/images/perfomance_tests_result.png)
