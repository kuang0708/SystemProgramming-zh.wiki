# 進程同步
你認為你在使用不同的進程，所以你不需要同步?再想想!在進程中可能沒有競態條件，但如果進程需要與周圍的系統交互，該怎麼辦?讓我們考慮一個激勵人心的例子
```cpp
void write_string(const char *data) {
    int fd = open("my_file.txt", O_WRONLY);
    write(fd, data, strlen(data));
    close(fd);
}

int main() {
    if(!fork()) {
        write_string("key1: value1");
        wait(NULL);
    } else {
        write_string("key2: value2");
    }
    return 0;
}
```
當程序編譯並運行時，如果沒有任何系統調用失敗，那麼我們應該得到如下所示的內容（假設文件一開始是空的）。
```
key1: value1
key2: value2
```
或是
```
key2: value2
key1: value1
```
## 中斷
但是，這裡有一個隱藏的細微差別。大多數係統調用都可以被`interrupted`，這意味著操作系統可以停止正在進行的系統調用，因為它需要停止進程。因此，阻止`fork``wait` `open`和`close`失敗——它們通常會進入完成——如果寫失敗會發生什麼?如果寫失敗且沒有`write`字節，則可以得到類似`key1: value1`或`key2: value2`的值。這是不正確的數據丟失，但不會損壞文件。如果在部分寫入之後寫入被中斷，會發生什麼?我們有各種各樣的瘋狂。例如,
```
key2: key1: value1
```
## 解決方案
那麼我們應該怎麼做呢？我們應該使用共享互斥鎖！考慮以下代碼。
```cpp
pthread_mutex_t * mutex = NULL;
pthread_mutexattr_t attr;

void write_string(const char *data) {
    pthread_mutex_lock(mutex);
    int fd = open("my_file.txt", O_WRONLY);
    int bytes_to_write = strlen(data), written = 0;
    while(written < bytes_to_write) {
        written += write(fd, data + written, bytes_to_write - written);
    }
    close(fd);
    pthread_mutex_unlock(mutex);
}

int main() {
    pthread_mutexattr_init(&attr);
    pthread_mutexattr_setpshared(&attr, PTHREAD_PROCESS_SHARED);
    pmutex = mmap (NULL, sizeof(pthread_mutex_t), 
                PROT_READ|PROT_WRITE, MAP_SHARED|MAP_ANON, -1, 0);
    pthread_mutex_init(pmutex, &attrmutex);
    if(!fork()) {
        write_string("key1: value1");
        wait(NULL);
        pthread_mutex_destroy(pmutex);
        pthread_mutexattr_destroy(&attrmutex); 
        munmap((void *)pmutex, sizeof(*pmutex));
    } else {
        write_string("key2: value2");
    }
    return 0;
}
```
代碼在 main 中所做的是使用一塊`shared`內存初始化進程共享互斥鎖。稍後您將了解到這個對`mmap`的調用所做的事情——暫時假設它創建了進程之間共享的內存。我們可以在這個特殊的內存塊中初始化`pthread_mutex_t`，並像往常一樣使用它。為了防止寫失敗，我們將`write`調用放在 while 迴圈中，只要還有字節可寫，該循環就會繼續寫。現在如果所有其他系統調用函數，應該有更多的競態條件。

大多數程序都試圖通過寫入單獨的文件來完全避免這個問題，但是最好知道進程之間存在互斥，它們是有用的。
## 你還能做什麼？
您可以使用之前教過的所有原語！屏障、信號量和條件變量都可以在共享內存上初始化，並以與其多線程對應物類似的方式使用。
## 好的，那我什麼時候用這個？
* 您不必擔心任意內存地址會成為競爭條件的候選地址。這意味著只有特定於`mmap`的區域或外部系統資源(如文件)才會處於危險之中。
* 您可以很好地隔離進程，因此，如果一個進程出現故障，系統可以保持完整
* 當您有很多線程時，創建一個進程可能會減輕系統負載

## 我需要記住細節嗎？
不，您只需要知道互斥鎖和其他同步原語可以跨進程共享。