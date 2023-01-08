# レビュー環境について
以下の環境でレビューしてください．
* 42VM (recommended)
* WLS

# 準備
## siegeのインストール
```sh
brew install siege
```
## nginxを止める
42VMではデフォルトでnginxが動いています．これを停止する必要があります．以下のコマンドを実行してください．
```sh
systemctl stop nginx
```

# レビュー

## Check configuration
以下の項目を確認します．
* ステータスコードは適切に返されるか（随時確認）
* 異なるポートで複数のサーバにアクセスできるか
* 異なるホスト名で複数のサーバにアクセスできるか
* デフォルトエラーページがセットアップされているか
* クライアントから送信されるボディサイズが指定できるか
* Setup routes in a server to diferent directories ?
* ディレクトリにアクセスしたときにデフォルトファイルが表示されるか


### 異なるポートで複数のサーバにアクセスできるか
- 8080でアクセス
```sh
curl -v http://127.0.0.1:8080
```
- 8081でアクセスする
```sh
curl -v http://127.0.0.1:8081
```

### 異なるホスト名で複数のサーバにアクセスできるか
- ホスト名`first`でアクセスする<br>
以下のコマンドを使用することで，ホスト名`first`で`127.0.0.1`にアクセスできる．
```sh
curl -v --resolve first:8080:127.0.0.1 http://first:8080/
```
- ホスト名`second`でアクセスする
```sh
curl -v --resolve second:8080:127.0.0.1 http://second:8080/
```

### デフォルトエラーページがセットアップされているか
以下の部分でデフォルトエラーページを設定しています．
```conf
	error_page	404 /error40x.html;
	error_page	501 /error50x.html;
```


### クライアントから送信されるボディサイズが指定できるか
PUTを実装しているので，PUTを使用します．
review.confの以下を書き換えます．<br>
デフォルトでは以下のようになっています．
```conf
	client_max_body_size 1000000;
```
これを以下のように書き換えます．
```conf
	client_max_body_size 3;
```
この状態で以下のようなリクエストを送信すると，
```sh
curl -v -X PUT -H "Content-Type: plain/text" --data "12345"
```
ステータスコード`413`が返されます．

### ディレクトリにアクセスしたときにデフォルトファイルが表示されるか
デフォルトだとautoindex onになっているので，これをoffにします．
```conf
		autoindex off;
```
これでディレクトリにアクセスしたときにでデフォルトのindex.htmlが表示されます．
```sh
curl -v http://127.0.0.1:8080/foo/
```
デフォルトのindexファイルは以下のように設定されています．
```conf
		index index.html;
```

## Check methods





## Check CGI

## 負荷テスト
siegeコマンドを使用して負荷テストを行う．以下のようなコマンドで実行する．
```sh
siege -vb http://127.0.0.1:8080
```

## ソケットの確認
```sh
watch -n 1 lsof -ni4
```

### ファイルディスクリプタの上限までクライアントを接続するテスト
- ファイルディスクリプタ上限の確認
```sh
ulimit -a
```
- Telnetでファイルディスクリプタの上限まで接続する
```sh
for i in $(seq 1 <FD_MAX + 1>); do telnet 127.0.0.1 <PORT> & done
```

例 (FD_MAXが1024で8080ポートで実行する場合)
```sh
for i in $(seq 1 1025); do telnet 127.0.0.1 8080 & done
```

```sh
pgrep telnet | xargs kill -9
```


## リークチェック
### valgrind
```sh
valgrind --leak-check=full  ./webserv config/review.conf
```
