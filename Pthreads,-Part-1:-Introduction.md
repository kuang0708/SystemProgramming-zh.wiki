# 介紹線程
## 甚麼是線程?
線程 是 thread-of-execution 的縮寫。它表示 CPU 已經(和將要)執行的指令序列。為了記住如何從函數調用返回，以及存儲自動變量和參數的值，線程使用 stack。
## 什麼是輕量級進程 (LWP)？它與線程有什麼關係？
綜合來說，線程是一個進程(這意味著創建線程類似於 fork )，除非沒有複製，即寫時沒有複製。這允許進程共享相同的位址空間、變量、heap、 file descriptors 等。

創建線程的實際系統調用類似於fork;這是克隆。我們不會細講，但你們可以閱讀[手冊](https://man7.org/linux/man-pages/man2/clone.2.html)記住這超出了本課程的直接範圍。

在很多情況下，LWP 或線程都比 fork 要好，因為創建它們的開銷要少得多。但在某些情況下(尤其是python使用了這個)，多處理是使代碼更快的方法。
## 線程的 stack 是如何工作的？
您的主函數(以及您可能調用的其他函數)具有自動變量。我們將使用 stack 將它們存儲在內存中，並使用一個簡單的指針(“ stack 指針”)來跟踪 stack的大小。如果線程調用另一個函數，我們將 stack 指針向下移動，以便為參數和自動變量提供更多空間。一旦它從函數返回，我們就可以將stack 指針移動回它以前的值。我們在stack 上保留一個舊的 stack 指針值的副本!這就是為什麼從一個函數返回是非常快的-它很容易'釋放'的內存使用的自動變量-我們只需要改變 stack 指針。

在一個多線程程序中，有多個stack ，但只有一個地址空間。 pthread 庫分配一些堆棧空間(在堆中或使用主程序堆棧的一部分)，並使用`clone`函數調用在該stack 位址啟動線程。總位址空間看起來像這樣。
![](https://camo.githubusercontent.com/b7421c306e75e9ecdd13c5fdac9afb27928398030a0fce9168c7d8cc844c6d39/68747470733a2f2f692e696d6775722e636f6d2f616332514477752e706e67)
## 我的進程可以有多少個線程？
您可以在一個進程中運行多個線程。您將免費獲得第一個線程!它運行你在'main'中編寫的代碼。如果您需要更多的線程，您可以調用`pthread_create`來使用 pthread 庫創建一個新線程。你需要傳遞一個指向函數的指針，以便線程知道從哪裡開始。

您創建的線程都位於同一個虛擬內存中，因為它們是同一個進程的一部分。因此，他們都可以看到堆，全局變量和程序代碼等。因此，您可以讓兩個(或更多) cpu 同時在同一個進程中運行您的程序。由操作系統將線程分配給 cpu。如果你有比CPU更多的活動線程，那麼內核會在短時間內將線程分配給一個 CPU (或者直到它沒有事情可做)，然後自動切換 CPU，讓它在另一個線程上工作。例如，一個 CPU 可能正在處理遊戲 AI ，而另一個線程正在計算圖形輸出。
# 簡單使用
## Hello world pthread 範例
要使用 pthreads，您需要包含 `pthread.h` 並且您需要使用 `-pthread`（或 `-lpthread`）編譯器選項進行編譯。這個選項告訴編譯器你的程序需要線程支持
要創建線程，請使用函數` pthread_create`。這個函數有四個參數：
```cpp
int pthread_create(pthread_t *thread, const pthread_attr_t *attr,
                   void *(*start_routine) (void *), void *arg);
```
* 第一個是指向一個變量的指針，該變量將保存新創建線程的 id。
* 第二個是一個指向屬性的指針，我們可以使用它來調整和調優 pthread 的一些高級特性。
* 第三個是指向要運行的函數的指針
* 第四個是指向函數的指針
參數`void *(*start_routine) (void *)難以`讀取!它指的是接受`void *`指針並返回`void *`指針的指針。它看起來像一個函數聲明，除了函數名是用`(* ....)`包裝的

下面是最簡單的例子:
```cpp
#include <stdio.h>
#include <pthread.h>
// 記得設置編譯選項 - pthread

void *busy(void *ptr) {
// ptr 會指向 "Hi"
    puts("Hello World");
    return NULL;
}
int main() {
    pthread_t id;
    pthread_create(&id, NULL, busy, "Hi");
    while (1) {} // 永遠循環
}
```
如果我們想等待我們的線程完成使用`pthread_join`
```cpp
void *result;
pthread_join(id, &result);
```
在上面的例子中，`result`將是`null`，因為busy函數返回`null`。我們需要傳遞result的地址，因為`pthread_join`將寫入指標的內容。