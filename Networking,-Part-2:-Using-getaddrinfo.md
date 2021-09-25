## 如何使用 `getaddrinfo `將主機名轉換為 IP 地址？
函數`getaddrinfo`可以將人類可讀的域名(例如`www.illinois.edu`)轉換為 IPv4 和 IPv6 地址。事實上，它將返回一個 addrinfo 結構體的鍊錶:
```cpp
struct addrinfo {
    int              ai_flags;
    int              ai_family;
    int              ai_socktype;
    int              ai_protocol;
    socklen_t        ai_addrlen;
    struct sockaddr *ai_addr;
    char            *ai_canonname;
    struct addrinfo *ai_next;
};
```
它很容易使用。例如，假設您想要在[www.bbc.com](www.bbc.com)上找到 web 服務器的數字 IPv4 地址。我們分兩個階段來做。首先使用 getaddrinfo 建立一個可能連接的鍊錶。其次，使用`getnameinfo`將二進制地址轉換為可讀的形式。

```cpp
#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>

struct addrinfo hints, *infoptr; // 所以不需要使用 memset 全局變數

int main() {
    hints.ai_family = AF_INET; // AF_INET 僅表示 IPv4 位址

    int result = getaddrinfo("www.bbc.com", NULL, &hints, &infoptr);
    if (result) {
        fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(result));
        exit(1);
    }

    struct addrinfo *p;
    char host[256];

    for (p = infoptr; p != NULL; p = p->ai_next) {

        getnameinfo(p->ai_addr, p->ai_addrlen, host, sizeof (host), NULL, 0, NI_NUMERICHOST);
        puts(host);
    }

    freeaddrinfo(infoptr);
    return 0;
}
```
通常的輸出:
```
212.58.244.70
212.58.244.71
```
## [www.cs.illinois.edu](www.cs.illinois.edu) 如何轉換成 IP 位址？
魔法!不，說真的，我們使用的是一種叫做“DNS”(域名服務)的系統。如果一台機器沒有在本地保存答案，那麼它將發送一個 UDP 包到本地 DNS 服務器。該服務器可以依次查詢其他上游 DNS 服務器。

## DNS 安全嗎？
DNS本 身是快速的，但不安全。 DNS請求沒有加密，容易受到“中間人”攻擊。例如，咖啡店的互聯網連接可以很容易地破壞您的 DNS 請求，並返回特定域的不同 IP 地址

## 如何連接到 TCP 服務器（例如 Web 服務器？）
連接到遠程機器需要三個基本的系統調用：
```
getaddrinfo -- 確定遠程主機的遠程地址
socket      -- 創建套接字
connect     -- 使用套接字和地址信息連接到遠程主機
```
如果`getaddrinfo`調用成功，將創建`addrinfo`結構體的鍊錶，並將給定的指針設置為指向第一個結構體的指針。

套接字調用創建一個傳出套接字，並返回一個描述符(有時稱為'file descriptor')，該描述符可用於`read`和`write`等操作。從這個意義上說，它是`open `file stream 的網絡模擬——只不過我們還沒有將套接字連接到任何東西!

最後，connect 調用嘗試連接到遠程計算機。我們傳遞原始的套接字描述符和存儲在 addrinfo 結構中的套接字地址信息。有不同種類的套接字地址結構(例如 IPv4 和 IPv6)可以需要更多的內存。因此，除了傳遞指針外，還傳遞了結構體的大小:

```cpp
// 從 addrinfo 結構中提取套接字地址信息：
connect(sockfd, p->ai_addr, p->ai_addrlen);
```

## 如何釋放為 addrinfo 結構的鍊錶分配的記憶體？
作為清理代碼的一部分，在最頂層的 `addrinfo`結構上調用 `freeaddrinfo`：

```cpp
void freeaddrinfo(struct addrinfo *ai);
```

## 如果 getaddrinfo 失敗，我可以使用 `strerror`打印出錯誤嗎？

不。 `getaddrinfo`的錯誤處理有點不同：
* 返回值是錯誤代碼（即不要使用 `errno`）
* 使用 `gai_strerror `獲取等效的短英文錯誤文本：

```cpp
int result = getaddrinfo(...);
if (result) { 
    const char *mesg = gai_strerror(result); 
    ...
}
```
## 我可以隻請求 IPv4 或 IPv6 連接嗎？只有 TCP？
是的！使用傳遞到 `getaddrinfo `的 addrinfo 結構來定義您想要的連接類型。
例如，要指定基於 IPv6 的基於流的協議：
```cpp
struct addrinfo hints;
memset(&hints, 0, sizeof (hints));

hints.ai_family = AF_INET6; // 只需要 IPv6（對 IPv4 使用 AF_INET）
hints.ai_socktype = SOCK_STREAM; // 只想要基於流的連接
```

## 使用 `gethostbyname `的代碼範例怎麼樣？
舊函數`gethostbyname`已棄用;這是把主機名轉換成 IP 地址的老方法。端口地址仍然需要使用 htons 功能手動設置。使用較新的`getaddrinfo`來編寫支持 IPv4 和 IPv6 的代碼要容易得多

## 有那麼容易嗎！？
是的,沒有。創建一個簡單的 TCP 客戶端是很容易的——但是網絡通信提供了許多不同的抽象級別，並且可以在每個抽象級別上設置一些屬性和選項(例如，我們還沒有討論過`setsockopt`，它可以操縱套接字的選項)。

## 進一步閱讀
有關更多信息，請參閱 [Beej 的指南。](https://beej.us/guide/bgnet/html//index.html)