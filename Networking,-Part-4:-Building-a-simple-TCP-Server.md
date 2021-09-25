## 什麼是 `htons`，什麼時候使用？
整數可以以最低有效字節優先或最高有效字節優先表示。只要機器本身內部一致，這兩種方法都是合理的。對於網絡通信，我們需要對約定的格式進行標準化。

`htons(xyz)` 以網絡字節順序返回 16 位無符號整數 'short' 值 xyz。 `htonl(xyz)` 以網絡字節順序返回 32 位無符號整數 'long' 值 xyz。

這些函數被讀取為'host to network';逆函數(ntohs, ntohl)將網絡有序的字節值轉換為主機有序的順序。那麼，主序是小端序還是大端序?答案是——這取決於你的機器!它取決於運行代碼的主機的實際體系結構。如果體系結構恰好與網絡排序相同，那麼這些函數的結果只是參數。對於 x86 機器，主機和網絡的順序是不同的。

摘要:當你讀或寫低級別 C 網絡結構(例如端口和地址信息)時，記住使用上述功能以確保正確地轉換到/從機器格式。否則可能顯示或指定的值不正確。

## 用於創建服務器的“四大”網絡呼叫是什麼？

創建 TCP 服務器所需的四個系統調用是:`socket`、`bind`、`listen`和`accept`。每一個都有一個特定的目的，應該按上述順序調用

端口信息(由 bind 使用)可以手動設置(許多舊的僅使用 ipv4 的 C 代碼示例可以這樣做)，或者使用`getaddrinfo`創建

我們稍後也會看到 setsockopt 的例子。
## 呼叫`socket`的目的是什麼？
為網絡通信創建一個端點。新套接字本身並不是特別有用;雖然我們已經指定了一個包或基於流的連接，但它並沒有綁定到特定的網絡接口或端口。相反，套接字返回一個網絡描述符，可以用於以後的綁定、監聽和接受調用。
## 呼叫`bind`的目的是什麼？
`bind`呼叫將抽象套接字與實際的網絡接口和端口關聯起來。可以在 TCP 客戶端上呼叫 bind，但通常沒有必要指定出端口。

## 呼叫`listen`的目的是什麼？
`listen`調用指定傳入的未處理連接數的隊列大小，即尚未通過 `accept `分配網絡描述符的高性能服務器的典型值為 128 或更多。
## 為什麼服務器套接字是被動的？

服務器套接字不主動嘗試連接到另一個主機;相反，它們等待傳入的連接。另外，當對等端斷開連接時，服務器套接字不會關閉。相反，客戶端與服務器上特定於該連接的獨立活動套接字通信。

唯一的 TCP 連接由元組`(source ip, source port, destination ip, destination port)`來標識。從一個 web 瀏覽器到同一個服務器端口(例如端口 80)可能有多個連接，因為每個到達的數據包的源端口是唯一的。即為一個特定的服務器端口(例如,端口 80)可以是一個被動服務器套接字但是有多個活動套接字(每個當前打開一個連接)和服務器的操作系統維護一個查找表,將獨特的元組與活躍的套接字,所以傳入的數據包可以正確路由到正確的套接字。

## 呼叫`accept`的目的是什麼？

一旦服務器套接字被初始化，服務器調用`accept`等待新的連接。與`socket``bind `和`listen`不同，這個調用會阻塞。例如，如果沒有新的連接，這個調用將阻塞，只有當一個新的客戶端連接時才返回。返回的 TCP 套接字與一個特定的元組`(client IP, client port, server IP, server port)`相關聯，並將用於所有與該元組匹配的未來傳入和傳出的 TCP 包。

注意，`accept`呼叫返回一個新的文件描述符。這個文件描述符是特定於特定客戶端的。使用服務器 I/O 的原始服務器套接字描述符，然後想知道網絡代碼為什麼會失敗，這是一個常見的編程錯誤。

## 創建 TCP 服務器有哪些問題？
* 使用被動服務器套接字的套接字描述符(如上所述)
* 沒有為 getaddrinfo 指定 SOCK_STREAM 要求
* 不能重用現有的端口。
* 未初始化未使用的結構項
* 如果當前端口正在使用，`bind`呼叫將失敗

請注意，端口是每台機器，而不是每個進程或每個用戶。換句話說，當另一個進程正在使用該端口時，您不能使用端口 1234。更糟糕的是，在進程完成後，端口在預設情況下會被“綁定”。
## 服務器代碼範例
下面顯示了一個工作簡單的服務器示例。注意，這個例子是不完整的——例如，它既沒有關閉套接字描述符，也沒有釋放由`getaddrinfo`創建的內存

```cpp
#include <string.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>
#include <unistd.h>
#include <arpa/inet.h>

int main(int argc, char **argv) {
    int s;
    int sock_fd = socket(AF_INET, SOCK_STREAM, 0);

    struct addrinfo hints, *result;
    memset(&hints, 0, sizeof (struct addrinfo));
    hints.ai_family = AF_INET;
    hints.ai_socktype = SOCK_STREAM;
    hints.ai_flags = AI_PASSIVE;

    s = getaddrinfo(NULL, "1234", &hints, &result);
    if (s != 0) {
        fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(s));
        exit(1);
    }

    if (bind(sock_fd, result->ai_addr, result->ai_addrlen) != 0) {
        perror("bind()");
        exit(1);
    }

    if (listen(sock_fd, 10) != 0) {
        perror("listen()");
        exit(1);
    }
    
    struct sockaddr_in *result_addr = (struct sockaddr_in *) result->ai_addr;
    printf("Listening on file descriptor %d, port %d\n", sock_fd, ntohs(result_addr->sin_port));

    printf("Waiting for connection...\n");
    int client_fd = accept(sock_fd, NULL, NULL);
    printf("Connection made: client_fd=%d\n", client_fd);

    char buffer[1000];
    int len = read(client_fd, buffer, sizeof (buffer) - 1);
    buffer[len] = '\0';

    printf("Read %d chars\n", len);
    printf("===\n");
    printf("%s\n", buffer);

    return 0;
}
```

## 為什麼我的服務器不能重用端口？
預設情況下，當服務器套接字關閉時，端口不會立即釋放。相反，端口進入"TIMED-WAIT"狀態。這可能會在開發過程中導致嚴重的混亂，因為超時可能會使有效的網絡代碼看起來失敗。

為了能夠立即重用端口，在綁定端口之前指定`SO_REUSEPORT`。

```cpp
int optval = 1;
setsockopt(sfd, SOL_SOCKET, SO_REUSEPORT, &optval, sizeof (optval));

bind(....
```

這是 Here's [an extended stackoverflow introductory discussion of `SO_REUSEPORT`](http://stackoverflow.com/questions/14388706/socket-options-so-reuseaddr-and-so-reuseport-how-do-they-differ-do-they-mean-t).