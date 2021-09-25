### 不要浪費時間等待
通常，當呼叫`read()`時，如果數據還不可用，它將等待數據準備好後，函數才返回。當您從磁盤讀取數據時，這種延遲可能不會太長，但是當您從一個較慢的網絡連接讀取數據時，如果它真的到達的話，那麼它可能需要很長時間才能到達。

POSIX 允許您在文件描述符上設置一個標誌，以便對該文件描述符上的`read()`的任何調用都將立即返回，無論它是否已經完成。當文件描述符處於這種模式時，呼叫`read()`將啟動 read 操作，當它工作時，您可以做其他有用的工作。這被稱為“非阻塞”模式，因為對`read()`的調用不會阻塞。

將文件描述符設置為非阻塞:

```cpp
    // fd 是我的 file descriptor
    int flags = fcntl(fd, F_GETFL, 0);
    fcntl(fd, F_SETFL, flags | O_NONBLOCK);
```
對於套接字，您可以通過將 `SOCK_NONBLOCK `添加到 `socket()` 的第二個參數來以非阻塞模式創建它：

```cpp
    fd = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK, 0);
```
當文件處於非阻塞模式時，呼叫`read()`，它將立即返回可用的字節。假設從服務器到達套接字的另一端有100 個字節，您呼叫`read(fd, buf, 150)`。 Read 將立即返回值為 100，這意味著它讀取了您要求的 150 個字節中的 100 個。假設您嘗試通過調用 `read(fd, buf+100, 50)` 讀取剩餘數據，但最後 50 個字節仍然沒有到達。 `read()`將返回-1並將全局錯誤變量 errno 設置為 EAGAIN 或 EWOULDBLOCK。這是系統告訴你數據還沒準備好的方式。

`Write()`也可以在非阻塞模式下工作。假設您希望使用套接字向遠程服務器發送40000個字節。系統一次只能發送這麼多字節。普通系統一次可以發送大約 23,000 字節。在非阻塞模式下，`write(fd, buf, 40000)`將返回它能夠立即發送的字節數，即大約 23,000 個。如果你馬上再次呼叫`write()`，它將返回 -1 並將 errno 設置為 EAGAIN 或 EWOULDBLOCK。這是系統告訴您它還在忙著發送最後一塊數據，還沒有準備好發送更多數據的方式。

## 如何檢查 I/O 何時完成？
有幾種方法。讓我們看看如何使用 *select* 和 *epoll* 來做到這一點。

select
```cpp
    int select(int nfds, 
               fd_set *readfds, 
               fd_set *writefds,
               fd_set *exceptfds, 
               struct timeval *timeout);
```
給定三組文件描述符，`select()` 將等待這些文件描述符中的任何一個變為“就緒”。

* `readfds `-當有可讀數據或已到達 EOF 時，`readfds`中的文件描述符就準備好了。
* `Writefds`——當調用 write() 成功時，`Writefds`中的文件描述符就準備好了。
* `exceptds`—系統特定的，未定義的。傳遞 NULL。

`Select()`返回已準備好的文件描述符的總數。如果在 timeout 定義的時間內沒有一個就緒，它將返回0。在`select()`返回後，調用者將需要遍歷 readfds 和/或 writefds 中的文件描述符，以查看哪些文件描述符已經就緒。由於 readfds 和 writefds 同時充當輸入和輸出參數，當`select()`表明有準備好的文件描述符時，它將覆蓋它們以只反映準備好的文件描述符。除非調用方打算只調用一次`select()`，否則最好在調用之前保存 readfds 和 writefds 的副本。

```cpp
    fd_set readfds, writefds;
    FD_ZERO(&readfds);
    FD_ZERO(&writefds);
    for (int i=0; i < read_fd_count; i++)
      FD_SET(my_read_fds[i], &readfds);
    for (int i=0; i < write_fd_count; i++)
      FD_SET(my_write_fds[i], &writefds);

    struct timeval timeout;
    timeout.tv_sec = 3;
    timeout.tv_usec = 0;

    int num_ready = select(FD_SETSIZE, &readfds, &writefds, NULL, &timeout);

    if (num_ready < 0) {
      perror("error in select()");
    } else if (num_ready == 0) {
      printf("timeout\n");
    } else {
      for (int i=0; i < read_fd_count; i++)
        if (FD_ISSET(my_read_fds[i], &readfds))
          printf("fd %d is ready for reading\n", my_read_fds[i]);
      for (int i=0; i < write_fd_count; i++)
        if (FD_ISSET(my_write_fds[i], &writefds))
          printf("fd %d is ready for writing\n", my_write_fds[i]);
    }
```

[有關 select() 的更多信息](https://pubs.opengroup.org/onlinepubs/9699919799/functions/select.html)

## epoll
_epoll_不是 POSIX 的一部分，但它受到 Linux 的支持。等待許多文件描述符是一種更有效的方法。它會告訴你哪些描述符已經準備好了。它甚至為您提供了一種使用每個描述符存儲少量數據的方法，如數組索引或指針，使訪問與該描述符關聯的數據更容易。

要使用 epoll，首先必須使用[epoll_create()](https://linux.die.net/man/2/epoll_create)創建一個特殊的 file descriptors。你不會讀或寫這個 file descriptors;您只需將它傳遞給其他 epoll_xxx 函數，並在最後對它呼叫 close()。
```cpp
    epfd = epoll_create(1);
```
對於要使用 epoll 監視的每個 file descriptor，您需要使用帶有 `EPOLL_CTL_ADD `選項的 [epoll_ctl()](https://linux.die.net/man/2/epoll_ctl) 將其添加到 epoll 數據結構中。您可以向其中添加任意數量的 file descriptors。

```cpp
    struct epoll_event event;
    event.events = EPOLLOUT;  // EPOLLIN==讀, EPOLLOUT==寫
    event.data.ptr = mypointer;
    epoll_ctl(epfd, EPOLL_CTL_ADD, mypointer->fd, &event)
```
要等待一些 file descriptors 就緒，請使用[epoll_wait()](https://linux.die.net/man/2/epoll_wait)。它填充的 epoll_event 結構體將包含您在 event 中提供的數據。當您添加這個 file descriptor 時。這使得您可以很容易地查找與該 file descriptor 關聯的自己的數據。

```cpp
    int num_ready = epoll_wait(epfd, &event, 1, timeout_milliseconds);
    if (num_ready > 0) {
      MyData *mypointer = (MyData*) event.data.ptr;
      printf("ready to write on %d\n", mypointer->fd);
    }
```

假設您正在等待向 file descriptors寫入數據，但現在您想等待從它讀取數據。只需使用帶有`EPOLL_CTL_MOD`選項的`epoll_ctl()`來更改您正在監視的操作類型。

```cpp
    event.events = EPOLLIN;
    event.data.ptr = mypointer;
    epoll_ctl(epfd, EPOLL_CTL_MOD, mypointer->fd, &event);
```
要從 epoll 取消訂閱一個 file descriptors ，而讓其他 file descriptors 保持活動狀態，請使用 `epoll_ctl`() 和 `EPOLL_CTL_DEL `選項。

```cpp
    epoll_ctl(epfd, EPOLL_CTL_DEL, mypointer->fd, NULL);
```
要關閉 epoll 實例，請關閉它的 file descriptor。

```cpp
    close(epfd);
```
除了非阻塞的`read()`和`write()`之外，任何對非阻塞套接字`connect()`的調用都是非阻塞的。要等待連接完成，使用`select()`或 epoll 來等待套接字可寫。

## 關於選擇邊緣情況的有趣部落客文章
[https://idea.popcount.org/2017-01-06-select-is-fundamentally-broken/](https://idea.popcount.org/2017-01-06-select-is-fundamentally-broken/)