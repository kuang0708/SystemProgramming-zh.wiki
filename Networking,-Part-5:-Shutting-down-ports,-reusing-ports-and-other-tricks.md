## 關機和關閉有什麼區別？
當您不再需要從套接字讀取更多數據、寫入更多數據或已經完成這兩項操作時，使用`shutdown`呼叫。當您關閉套接字以便進一步寫入(或讀取)時，該信息也會發送到連接的另一端。例如，如果您關閉套接字以便在服務器端進行進一步的寫入，那麼片刻之後，阻塞的`read`調用可能返回 0，表示不再需要更多的字節。

當進程不再需要套接字文件描述符時，使用`close`。

如果在創建套接字文件描述符之後進行`fork`，那麼所有進程都需要在重用套接字資源之前關閉該套接字。如果為了進一步讀取而關閉套接字，那麼所有進程都會受到影響，因為您更改了套接字，而不僅僅是 file descriptor.。

編寫良好的代碼會在調用`close`之前`shutdown`套接字。

## 當我重新運行我的服務器代碼時，它不起作用！為什麼？
預設情況下，在套接字關閉後，端口進入超時狀態，在此期間不能重新使用（“綁定到新套接字”）。 

可以通過在綁定到端口之前設置套接字選項 REUSEPORT 來禁用此行為：

```cpp
    int optval = 1;
    setsockopt(sock_fd, SOL_SOCKET, SO_REUSEPORT, &optval, sizeof(optval));

    bind(sock_fd, ...);
```

## TCP 客戶端可以綁定到特定端口嗎？

是的!事實上，傳出的 TCP 連接會自動綁定到客戶端上一個未使用的端口上。通常不需要在客戶端顯式設置端口，因為系統會智能地在合理的接口上找到未使用的端口(例如無線卡，如果當前連接的是 WiFi 連接)。但是，如果您需要專門選擇一個特定的以太網卡，或者防火牆只允許從特定的端口值範圍發出連接，那麼它可能會很有用。

要顯式綁定到以太網接口和端口，請在`connect`之前呼叫`bind`

## 我構建了一個簡單的 TCP 客戶端或服務器，但我的進程有時會退出！為什麼？

如果你的進程寫入一個套接字，而這個套接字已經被 TCP 連接的另一端關閉了，那麼你的進程將會收到一個 SIGPIPE 信號。在前面關於管道的討論中，您可能還記得默認操作是關閉進程。解決方法是忽略 SIGPIPE 信號或實現您自己的信號處理程序

```cpp
void handle_sigpipe(int signal) {
  char mesg[1000];
  sprintf(mesg, "\n****** SIGPIPE  - no one is listening :-( ******\n");
  write(1, mesg, strlen(mesg));
}
```
並使用`signal`（或較新的 `sigaction `或 `pthread_sigmask`）註冊信號處理程序...
```cpp
signal(SIGPIPE,handle_sigpipe)
```
## 誰連接到我的服務器？
通過傳遞 sockaddr 結構體，`accept`系統調用可以選擇性地提供關於遠程客戶機的信息。不同的協議有不同的 `struct sockaddr` 變體，它們的大小不同。最簡單的結構是`sockaddr_storage`，它足夠大，可以表示所有可能的 sockaddr 類型。注意，C 沒有任何繼承模型。因此，我們需要顯式地將結構體強制轉換為'基類型'結構體 sockaddr。

```cpp
    struct sockaddr_storage clientaddr;
    socklen_t clientaddrsize = sizeof(clientaddr);
    int client_id = accept(passive_socket,
            (struct sockaddr *) &clientaddr,
             &clientaddrsize);
```

我們已經看到了`getaddrinfo`，它可以構建 addrinfo 條目的鍊錶(每個鍊錶都可以包含套接字配置數據)。如果我們想將套接字數據轉換為 IP 和端口地址，該怎麼辦?輸入`getnameinfo`，它可用於將本地或遠程套接字信息轉換為域名或數字 IP。類似地，端口號可以表示為服務名(例如:"http"端口 80)。在下面的示例中，我們請求客戶端 IP 位址和端口號的數字版本。
```cpp
    socklen_t clientaddrsize = sizeof(clientaddr);
    int client_id = accept(sock_id, (struct sockaddr *) &clientaddr, &clientaddrsize);
    char host[256], port[256];
    getnameinfo((struct sockaddr *) &clientaddr,
          clientaddrsize, host, sizeof(host), port, sizeof(port),
          NI_NUMERICHOST | NI_NUMERICSERV);
```
要做的事：討論 NI_MAXHOST 和 NI_MAXSERV，以及 NI_NUMERICHOST

## getnameinfo 範例：我的 IP 位址是什麼？ 
要獲取當前機器的 IP 位址鍊錶，使用`getifaddrs`，它將返回 IPv4 和 IPv6 IP 位址鍊錶(也可能是其他接口)。我們可以檢查每個條目並使用`getnameinfo`打印主機的 IP 地址。 ifaddrs 結構體包含家族，但不包含結構體的大小。因此，我們需要基於族(IPv4 vs IPv6)手動確定結構體的大小。
```cpp
 (family == AF_INET) ? sizeof(struct sockaddr_in) : sizeof(struct sockaddr_in6)
```
完整的代碼如下所示。

```cpp
    int required_family = AF_INET; // 把 IPv6，更改為 AF_INET6
    struct ifaddrs *myaddrs, *ifa;
    getifaddrs(&myaddrs);
    char host[256], port[256];
    for (ifa = myaddrs; ifa != NULL; ifa = ifa->ifa_next) {
        int family = ifa->ifa_addr->sa_family;
        if (family == required_family && ifa->ifa_addr) {
            if (0 == getnameinfo(ifa->ifa_addr,
                                (family == AF_INET) ? sizeof(struct sockaddr_in) :
                                sizeof(struct sockaddr_in6),
                                host, sizeof(host), port, sizeof(port)
                                 , NI_NUMERICHOST | NI_NUMERICSERV  ))
                puts(host);
            }
        }
```

## 我機器的 IP 位址是多少（shell版）
答：使用 `ifconfig`（或 Windows 的 ipconfig） 但是這個命令會為每個接口生成大量輸出，所以我們可以使用 grep 過濾輸出
```
ifconfig | grep inet

Example output:
	inet6 fe80::1%lo0 prefixlen 64 scopeid 0x1 
	inet 127.0.0.1 netmask 0xff000000 
	inet6 ::1 prefixlen 128 
	inet6 fe80::7256:81ff:fe9a:9141%en1 prefixlen 64 scopeid 0x5 
	inet 192.168.1.100 netmask 0xffffff00 broadcast 192.168.1.255
```