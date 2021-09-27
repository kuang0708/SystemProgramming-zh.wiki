## 我如何以及為什麼使用 `sigaction`？
您應該使用`sigaction`而不是`signal`，因為它有更好定義的語義。`signal`在不同的操作系統上做不同的事情，這是不好的。 `Sigaction`的可移植性更強，如果需要的話，它可以更好地為線程定義。

要改變一個進程的“信號配置”，即當一個信號被傳遞到你的進程時會發生什麼，請使用`sigaction`

您可以使用系統調用`sigaction`來設置信號的當前處理程序或讀取特定信號的當前信號處理程序。

```cpp
int sigaction(int signum, const struct sigaction *act, struct sigaction *oldact);
```
sigaction 結構體包括兩個回調函數（我們將只看“處理程序”版本）、一個信號掩碼和一個標誌字段 -

```cpp
struct sigaction {
    void     (*sa_handler)(int);
    void     (*sa_sigaction)(int, siginfo_t *, void *);
    sigset_t   sa_mask;
    int        sa_flags;
}; 
```

## 如何將`signal`調用轉換為等效的 `sigaction`呼叫？
假設您為警報信號安裝了一個信號處理程序，
```cpp
signal(SIGALRM, myhandler);
```

等效的 `sigaction`代碼是：
```cpp
struct sigaction sa; 
sa.sa_handler = myhandler;
sigemptyset(&sa.sa_mask);
sa.sa_flags = 0; 
sigaction(SIGALRM, &sa, NULL)
```
但是，我們通常也可以設置掩碼和 flags 字段。掩碼是在信號處理程序執行期間使用的臨時信號掩碼。 SA_RESTART 標誌將自動重啟一些(但不是所有)系統調用，否則這些調用會提前返回(帶有 EINTR 錯誤)。後者意味著我們可以在一定程度上簡化其餘的代碼，因為可能不再需要重新啟動循環。

```cpp
sigfillset(&sa.sa_mask);
sa.sa_flags = SA_RESTART; /* 如果被處理程序中斷，則重新啟動函數 */     
```

## 我如何使用 sigwait？

Sigwait 可以用來一次讀取一個掛起信號。 `Sigwait`用於同步地等待信號，而不是在回調中處理它們。 sigwait 在多線程程序中的典型用法如下所示。注意，線程信號掩碼是先設置的(並且將被新線程繼承)。這將阻止信號被傳遞，因此它們將一直處於掛起狀態，直到 sigwait 被呼叫。還請注意，sigwait 使用了相同的 set sigset_t變量——除了它不是設置被阻塞的信號集，而是被用作 sigwait 可以捕獲和返回的信號集。

編寫自定義信號處理線程(如下面的示例)而不是回調函數的一個優點是，您現在可以使用更多的C庫和系統函數，否則這些函數無法在信號處理程序中安全地使用，因為它們不是異步信號安全的。

基於 `http://pubs.opengroup.org/onlinepubs/009695399/functions/pthread_sigmask.html`

```cpp
static sigset_t   signal_mask;  /* 阻止信號       */

int main (int argc, char *argv[]) {
    pthread_t sig_thr_id;      /* 信號處理線程 ID */
    sigemptyset(&signal_mask);
    sigaddset(&signal_mask, SIGINT);
    sigaddset(&signal_mask, SIGTERM);
    pthread_sigmask(SIG_BLOCK, &signal_mask, NULL);

    /* 新線程將繼承該線程的掩碼 */
    pthread_create(&sig_thr_id, NULL, signal_thread, NULL);

    /* 應用程式碼*/
    ...
}

void *signal_thread (void *arg) {
    int       sig_caught;    /* 信號被捕獲      */

    /* 使用與我們想知道的信號集相同的掩碼！ */
    sigwait(&signal_mask, &sig_caught);
    switch (sig_caught) {
    case SIGINT:     /* 處理 SIGINT  */
        ...
        break;
    case SIGTERM:    /* 處理 SIGTERM */
        ...
        break;
    default:         /* 通常不應該發生 */
        fprintf(stderr, "\nUnexpected signal %d\n", sig_caught);
        break;
    }
}
```