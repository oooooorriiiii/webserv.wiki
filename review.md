# Review
## 負荷テスト
siegeコマンドを使用して負荷テストを行う．以下のようなコマンドで実行する．
`siege -vb http://127.0.0.1:8080`

## ソケットの確認
`watch -n 1 lsof -ni4`

### ファイルディスクリプタの上限までクライアントを接続するテスト

接続する
ファイルディスクリプタ上限の確認
`ulimit -a`
`for i in $(seq 1 <FD_MAX + 1>); do telnet 127.0.0.1 <PORT> & done`

例
$ for i in $(seq 1 1025); do telnet 127.0.0.1 8080 & done

切断する
`pgrep telnet | xargs kill -9`


## リークチェック
### valgrind
`valgrind --leak-check=full  ./webserv config/review.conf `



