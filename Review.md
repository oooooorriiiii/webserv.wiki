# レビュー環境について
以下の環境でレビューしてください．
* 42VM (recommended)
* WLS

# 準備
## siegeのインストール
```sh
apt-get install siege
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
* `allow method` が機能するかどうか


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
以下のコマンドを使用することで，ホスト名`first`で`127.0.0.1`にアクセスできる．<br>
同一ポート(8081)でホスト名をかえると異なるホストにアクセスできることを悪忍する．
- ホスト名`first`でアクセスする<br>
```sh
curl -v --resolve first:8081:127.0.0.1 http://first:8081/
```
- ホスト名`second`でアクセスする
```sh
curl -v --resolve second:8081:127.0.0.1 http://second:8081/
```

### デフォルトエラーページがセットアップされているか
以下の部分でデフォルトエラーページを設定しています．
```sh
curl -v --resolve webserv:8080:127.0.0.1 http://webserv:8080/
```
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
`other` サーバの設定を以下のようにしています．
```conf
	client_max_body_size 1;
```
この状態で以下のようなリクエストを送信すると，
```sh
curl -v --resolve other:8082:127.0.0.1 http://other:8082/  -X PUT -H "Content-Type: plain/text" --data "12345"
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

### `allow method` が機能するかどうか
以下を書き換えることで確認できます．
```conf
		allow_method GET POST DELETE PUT;
```

## Check methods
Telnet, curl, 簡単な静的ファイルなどを使用してmethodの挙動を確認します．<br>

### GET
- curlを使用した例
```sh
curl -v http://localhost:8080 -X GET
```


### POST
note: POSTの挙動に関して，RFCで明確な定義がされていません．<br>
**CGIの項目としてチェックします．**
私たちの実装では，CGIにbodyを投げるために利用します（HTTP詳説より）.
```sh
curl -v http://localhost:8080/cgi-bin/check-cgi-environ.py -X POST --data "abcd" | grep "CONTENT_LENGTH"
```
このコマンドで，CGIの環境変数（Meta variable）の"CONTENT_LENGTH"にリクエストボディのサイズが表示されます．

### PUT
POSTの代わりにPUTメソッドを実装しています．<br>
リクエストボディのデータを含むファイルをサーバ上に作成します．
```sh
curl -v http://localhost:8080/<upload-test-file-name> -X PUT --data "<file contents>"
```
同じ名前のファイルがアップロードされると内容が書き換わります．

### DELETE
指定されたサーバのファイルを削除します．
```sh
curl -v http://localhost:8080/<upload-test-file-name> -X DELETE
```

### UNKNOWN method
エラーを返します
```sh
curl -v http://localhost:8080 -X sonnanonaiyo
```



## Check CGI
以下をチェックします．
- CGIが動作するかどうか
- ［わからない］
- CGIがGET, POST, DELETEで使用できるか？
- エラーハンドリング
  - infinity loop
- サーバがクラッシュしない

### CGIが動作するか
以下を実行することで，python scriptによりCGIの環境変数が表示されるプログラムが実行されます．
```sh
curl -v http://localhost:8080/cgi-bin/check-cgi-environ.py
```

### エラーハンドリング
以下を実行することで，python scriptによりCGIで無限ループが実行されます．<br>
```sh
curl -v http://localhost:8080/cgi-bin/inf.py
```
デフォルトでは5秒でタイムアウトするようになっています．


## Check with a browser
### directory listing



## 負荷テスト
siegeコマンドを使用して負荷テストを行う．以下のようなコマンドで実行する．
```sh
siege -vb http://127.0.0.1:8080/html/index.html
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
