# 主題
* IPv4 和 IPv6
* TCP 和 UDP
* 基於丟包/連接
* 獲取位址信息
* DNS
* TCP 客戶端呼叫
* TCP 服務器呼叫
* shutdown
* recvfrom
* epoll  vs select
* RPC

# 問題
* IPv4 是什麼? IPv6 嗎?它們之間有什麼區別?
* TCP 是什麼? UDP 嗎?告訴我兩者的優點和缺點。什麼時候我會用一個而不用另一個?
* 哪個協議是少連接的，哪個是基於連接的?
* 域名是什麼? DNS 的路由是什麼?
* socket 做什麼?
* 建立 TCP 客戶端的調用有哪些?
* 建立 TCP 服務器的調用有哪些?
* 套接字關閉和關閉之間有什麼區別?
* 什麼時候可以使用 `read `和 `write`?那麼 `recvfrom `和 `sendto `呢?
* 與 `select `相比，`epoll `有什麼優勢?在 `epoll `上`select `怎麼樣?
* 什麼是遠程過程調用?什麼時候用呢?
* 編組/解組是什麼?為什麼 HTTP 不是 RPC?