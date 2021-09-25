# 什麼是 POSIX 錯誤處理？
在其他語言中，您可能會看到使用異常實現錯誤處理。儘管從技術上講，您可以在C中使用它們——您保留一個非常 try/catch 塊的堆棧，並使用 `setjmp`和 `longjmp`分別訪問這些塊——C 中的錯誤處理通常是通過 POSIX 錯誤處理完成的，代碼通常是這樣的。

```cpp
int ret = some_system_call()
if(ret == ERROR_CODE){
switch(errno){
// 根據 errno 號碼做不同的事情
}
}
```
在內核中，`goto`的使用被大量用於清理應用程序的不同部分。你不應該使用 gotos，因為它們會使代碼更難閱讀。在內核中的 gotos 是必要的，所以不要學習。

## 什麼是 errno，什麼時候設置？
POSIX 定義了一個特殊的整數 `errno`，它在系統調用失敗時設置。 `errno` 的初始值為零（即沒有錯誤）。當系統調用失敗時，它通常會返回 -1 以指示錯誤並設置 `errno`

## 多線程呢？
每個線程都有它自己的 `errno`副本。這非常有用；否則一個線程中的錯誤會干擾另一個線程的錯誤狀態。

## `errno`何時重置為零？
除非你把它重置為零!當系統調用成功時，它們不會重置`errno`的值。

這意味著，只有在知道系統調用失敗(例如，它返回 -1)時，才應該依賴 errno 的值。

## 用 `errno`的陷阱和最佳實踐是什麼？
當複雜的錯誤處理使用可能會改變`errno`值的庫調用或系統調用時，要小心。實際上，更安全的做法是將errno 的值複製到 int 變量中:

```cpp
// 不安全 - 第一個 fprintf 可能會在我們使用之前改變 errno 的值!
if (-1 == sem_wait(&s)) {
   fprintf(stderr, "An error occurred!");
   fprintf(stderr, "The error value is %d\n", errno);
}
// 更好的是，在進行更多系統和庫呼叫之前複製該值
if (-1 == sem_wait(&s)) {
   int errno_saved = errno;
   fprintf(stderr, "An error occurred!");
   fprintf(stderr, "The error value is %d\n", errno_saved);
}
```
同樣，如果您的信號處理程序進行任何系統或庫調用，那麼在返回之前保存 errno 的原始值並恢復該值是一種很好的做法：

```cpp
void handler(int signal) {
   int errno_saved = errno;

   // 進行可能改變 errno 的系統調用

   errno = errno_saved;
}
```
## 如何打印出與特定錯誤號相關的字符消息？
使用 `strerror`獲取錯誤值的簡短（英文）描述

```cpp
char *mesg = strerror(errno);
fprintf(stderr, "An error occurred (errno=%d): %s", errno, mesg);
```

## perror 和 strerror 有什麼關係？
在前幾頁中，我們使用 perror 將錯誤打印為標準錯誤。使用 `strerror`，我們現在可以編寫 `perror`的簡單實現：

```cpp
void perror(char *what) {
   fprintf(stderr, "%s: %s\n", what, strerror(errno));
}
```
## 使用 strerror 有哪些陷阱？

不幸的是`strerror`不是線程安全的。換句話說，兩個線程不能同時調用它!

有兩種解決方案:首先，我們可以使用互斥鎖來定義臨界區和本地緩衝區。在調用`strerror`的所有地方的所有線程都應該使用相同的互斥鎖

```cpp
pthread_mutex_lock(&m);
char *result = strerror(errno);
char *message = malloc(strlen(result) + 1);
strcpy(message, result);
pthread_mutex_unlock(&m);
fprintf(stderr, "An error occurred (errno=%d): %s", errno, message);
free(message);
```
或者，使用可移植性較差但線程安全的 `strerror_r`。 `perror`是線程安全的，這就是為什麼在可能的情況下在多線程環境中首選它。

## 什麼是 `EINTR`？ `sem_wait `意味著什麼？`read`？`write`？
當一個信號(如 SIGCHLD, SIGPIPE，…)被交付給進程時，一些系統調用可能會被中斷。此時，系統調用可能會返回而不執行任何操作!例如，字節可能沒有被讀/寫，信號量等待可能沒有等待。

可以通過檢查返回值以及`errno`是否為`EINTR`來檢測此中斷。在這種情況下，系統調用應該重試。通常可以看到包裝系統調用(例如sem_wait)的下列循環。

```cpp
while ((-1 == systemcall(...)) && (errno == EINTR)) { /* 重複! */}
```
注意寫 `== EINTR`，而不是` = EINTR`。 
或者，如果稍後需要使用結果值...

```cpp
while ((-1 == (result = systemcall(...))) && (errno == EINTR)) { /* 重複! */}
```

在 Linux 上，調用本地磁盤的`read`和`write`通常不會返回 EINTR (相反，函數會自動重新啟動)。但是，在對應於網絡流的文件描述符上調用`read`和`write`可能會返回 EINTR。

## 哪些系統調用可能會被中斷並需要包裝？
請使用手冊頁!手冊頁包括一個錯誤列表(例如 errno 值)，這些錯誤可能是由系統調用設置的。根據經驗，“慢”(阻塞)調用(例如寫入套接字)可能會被中斷，但快速的非阻塞調用(例如 pthread_mutex_lock)不會被中斷。

從 linux 信號 7 手冊頁:

"如果在系統調用或庫函數調用被阻塞時調用信號處理器，則:

* 信號處理程序返回後，調用會自動重新啟動;
* 或調用失敗，錯誤為 EINTR。這兩種行為中的哪一種發生取決於接口以及是否使用 SA_RESTART 標誌建立了信號處理程序(參見  sigaction(2))。具體細節因 UNIX 系統而異;下面是 Linux 的詳細信息。

如果對下列接口之一的阻塞調用被信號處理程序中斷，那麼如果使用了 SA_RESTART 標誌，則該調用將在信號處理程序返回後自動重新啟動;否則調用將失敗，並出現錯誤 EINTR:
* Read (2)， readv(2)， write(2)， writev(2) 和 ioctl(2) 調用“慢”設備。 “慢”設備是指 I/O 調用可能阻塞很長時間的設備，例如終端、管道或套接字。 (根據這個定義，磁盤不是慢設備。)如果在慢速設備上的 I/O 調用在被信號處理程序中斷時已經傳輸了一些數據，那麼調用將返回一個成功狀態(通常是傳輸的字節數)。

注意，很容易相信設置'SA_RESTART'標誌就足以使整個問題消失。不幸的是，事實並非如此:仍然有系統調用可能提前返回並設置 EINTR!詳見[信號(7)](https://cs-education.github.io/sysassets/man_pages/html/man7/signal.7.html)。

## 錯誤異常？
有一些 POSIX 實用程序有它們自己的錯誤號，並且不使用`errno`。一個例子是當您調用`getaddrinfo`時，它將返回錯誤代碼作為結果。用於檢查將返回的錯誤號轉換為字符串的函數是[gai_strerr](https://linux.die.net/man/3/gai_strerror)。