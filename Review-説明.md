# I/O Multiplexing
- pollを使用した
- fdのstatusがわかるようになる
- select/poll
  - poll
    - structを持つので情報が多い

- poll（select）を1回だけ使用しているか
  - `Socket::recieve_msg()`の中だけで1回だけ使用している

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

# Status code


