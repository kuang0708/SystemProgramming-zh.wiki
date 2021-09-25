## 如何創建 UDP 服務器？

有各種各樣的函數調用可用來發送 UDP 套接字。我們將使用較新的 getaddrinfo 來幫助建立套接字結構。

請記住，UDP 是一種簡單的基於包('數據圖')的協議;兩台主機之間沒有要建立的連接。

首先，初始化提示 addrinfo 結構體來請求一個 IPv6 的被動數據報套接字。

```cpp
memset(&hints, 0, sizeof(hints));
hints.ai_family = AF_INET6; // 使用 AF_INET 而不是 IPv4
hints.ai_socktype =  SOCK_DGRAM;
hints.ai_flags =  AI_PASSIVE;
```
接下來，使用 getaddrinfo 指定端口號（我們不需要指定主機，因為我們正在創建服務器套接字，而不是向遠程主機發送數據包）。

```cpp
getaddrinfo(NULL, "300", &hints, &res);

sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
bind(sockfd, res->ai_addr, res->ai_addrlen);
```

端口號小於 1024，因此程序需要`root`特權。我們還可以指定一個服務名而不是一個數字端口值。

到目前為止，這些調用與 TCP 服務器類似。對於基於流的服務，我們呼叫`listen`和 accept。對於我們的 udp 服務，我們可以開始等待套接字上的數據包的到達

```cpp
struct sockaddr_storage addr;
int addrlen = sizeof(addr);

// ssize_t recvfrom(int socket, void* buffer, size_t buflen, int flags, struct sockaddr *addr, socklen_t * address_len);

byte_count = recvfrom(sockfd, buf, sizeof(buf), 0, &addr, &addrlen);
```

addr 結構體將保存發送方(源)關於到達數據包的信息。注意`sockaddr_storage`類型足夠大，足以容納所有可能的套接字地址類型(例如 IPv4、IPv6 和其他套接字類型)。

## 完整代碼
```cpp
#include <string.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>
#include <unistd.h>
#include <arpa/inet.h>

int main(int argc, char **argv)
{
    int s;

    struct addrinfo hints, *res;
    memset(&hints, 0, sizeof(hints));
    hints.ai_family = AF_INET6; // 用於 IPv4 的 INET
    hints.ai_socktype =  SOCK_DGRAM;
    hints.ai_flags =  AI_PASSIVE;

    getaddrinfo(NULL, "300", &hints, &res);

    int sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);

    if (bind(sockfd, res->ai_addr, res->ai_addrlen) != 0) {
        perror("bind()");
        exit(1);
    }
    struct sockaddr_storage addr;
    int addrlen = sizeof(addr);

    while(1){
        char buf[1024];
        ssize_t byte_count = recvfrom(sockfd, buf, sizeof(buf), 0, &addr, &addrlen);
        buf[byte_count] = '\0';

        printf("Read %d chars\n", byte_count);
        printf("===\n");
        printf("%s\n", buf);
    }

    return 0;
}
```
