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