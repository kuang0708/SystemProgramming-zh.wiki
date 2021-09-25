## `socket`
`int socket(int domain, int socket_type, int protocol);`

Socket 創建一個帶域的套接字(例如 IPv4 的 AF_INET 或 IPv6 的 AF_INET6)， `socket_type `是使用UDP 還是 TCP 或其他套接字類型，`protocol`是協議配置的可選選擇(對於我們的示例，我們可以將這個默認值設置為0)。這個調用在內核中創建了一個套接字對象，可以用它與外部世界/網絡通信。您可以使用`getaddressinfo`的結果來填寫`socket`參數，或者手動提供它們。

socket調用返回一個整數——一個文件描述符——並且，對於 TCP 客戶端，你可以像使用常規的文件描述符那樣使用它，例如，你可以使用`read`和`write`來接收或發送數據包。

TCP套接字類似於`pipes`，除了它們允許全雙工通信，即你可以在兩個方向獨立地發送和接收數據。

## `getaddressinfo`
我們在上一節中看到了這一點！你是這方面的專家。

## `connect`
`int connectok = connect(int sockfd, const struct sockaddr *addr, socklen_t addrlen);`

傳遞`connect`套接字文件描述符、您想要連接到的地址以及地址結構的字節長度。為了幫助識別錯誤和錯誤，最好檢查所有網絡調用(包括`connect`)的返回值

## `read`/`write`
一旦連接成功，就可以像任何舊的文件描述符一樣讀寫了。請記住，如果您連接到一個網站，您希望符合 HTTP 協議規範，以便獲得任何有意義的結果。有一些庫可以做到這一點，通常您不會在套接字級別進行連接，因為它周圍還有其他庫或包。

讀或寫的字節數可能小於預期。因此檢查 read 和 write 的返回值是很重要的。

## 完整的簡單 TCP 客戶端範例

```cpp
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>
#include <unistd.h>

int main(int argc, char **argv) {
    int s;
    int sock_fd = socket(AF_INET, SOCK_STREAM, 0);

    struct addrinfo hints, *result;
    memset(&hints, 0, sizeof (struct addrinfo));
    hints.ai_family = AF_INET; /* 只有 IPv4  */
    hints.ai_socktype = SOCK_STREAM; /* TCP */

    s = getaddrinfo("www.illinois.edu", "80", &hints, &result);
    if (s != 0) {
        fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(s));
        exit(1);
    }

    if (connect(sock_fd, result->ai_addr, result->ai_addrlen) == -1) {
        perror("connect");
        exit(2);
    }

    char *buffer = "GET / HTTP/1.0\r\n\r\n";
    printf("SENDING: %s", buffer);
    printf("===\n");

    // 對於這個簡單的演示，假設 write() 一次性發送所有字節並且不被中斷

    write(sock_fd, buffer, strlen(buffer));

    char resp[1000];
    int len = read(sock_fd, resp, 999);
    resp[len] = '\0';
    printf("%s\n", resp);

    return 0;
}
```
範例輸出：
```
SENDING: GET / HTTP/1.0

===
HTTP/1.1 200 OK
Date: Mon, 27 Oct 2014 19:19:05 GMT
Server: Apache/2.2.15 (Red Hat) mod_ssl/2.2.15 OpenSSL/1.0.1e-fips mod_jk/1.2.32
Last-Modified: Fri, 03 Feb 2012 16:51:10 GMT
ETag: "401b0-49-4b8121ea69b80"
Accept-Ranges: bytes
Content-Length: 73
Connection: close
Content-Type: text/html

Provided by Web Services at Public Affairs at the University of Illinois
```

## 評論 HTTP 請求和響應
上面的示例演示了使用超文本傳輸協議向服務器發出的請求。使用以下請求請求網頁（或其他資源）：
```
GET / HTTP/1.0

```
有四個部分(例如方法GET,POST，…);資源(例如/ /index.html /image.png);協議“HTTP/1.0”和兩個新行(\r\n\r\n)

服務器的第一個響應行描述了使用的 HTTP 版本和請求是否成功使用 3 位回傳代碼:
```
HTTP/1.1 200 OK
```

如果客戶端請求了一個不存在的文件，例如`GET /nosuchfile.html HTTP/1.0 `那麼第一行包含的響應代碼就是眾所周知的 404 回傳代碼：
```
HTTP/1.1 404 Not Found
```
