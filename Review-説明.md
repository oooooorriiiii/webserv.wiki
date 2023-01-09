# I/O Multiplexing
[レビュー説明資料 katataku/webserv](https://github.com/katataku/webserv/wiki/%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC%E8%AA%AC%E6%98%8E%E8%B3%87%E6%96%99#io-multiplexingio%E5%A4%9A%E9%87%8D%E5%8C%96) を参考に作成

## I/O Multiplexingとは
1つのプロセス（スレッド）で複数のクライアントからのリクエストを処理できるようにすること

## 実装
select/poll/epollを使用して実装できる<br>
私たちのチームではpollを使用しています．

## 確認事項
- poll（select）を1回だけ使用しているか
  - `Socket::recieve_msg()`の中だけで1回だけ使用しています

- read/recv/write/send
  - POLLIN/POLLOUTを用いてI/Oを管理している
  - POLLIN
    - リクエストがあることを確認
  - POLLOUT
    - レスポンスがあることを確認
    - 400以上は必ずcloseするようになっている（チーム定義）
  - `Socket::recieve_msg_from_connected_client`の中でrecvを使用している
    - read/recv
    - write/send

  - errnoをチェックしていないか
    - read/recv/write/send のあとにerrnoをチェックしてはいけないらしい

  - 



