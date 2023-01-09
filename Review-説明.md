I/O Multiplexing
- pollを使用した
- fdのstatusがわかるようになる
- select/poll
  - poll
    - structを持つので情報が多い

- poll（select）を1回だけ使用しているか
  - `Socket::recieve_msg()`の中だけで1回だけ使用している

- read/recv/write/send
  - POLLIN
    - リクエストがあることを確認
  - POLLOUT
    - レスポンスがあることを確認
  - `Socket::recieve_msg_from_connected_client`の中でrecvを使用している
    - read/recv
    - write/send