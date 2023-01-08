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

切断する
```sh
pgrep telnet | xargs kill -9
```


## リークチェック
### valgrind
```sh
valgrind --leak-check=full  ./webserv config/review.conf
```
