# 解決臨界區
## 什麼是臨界區？
臨界段是一段每次只能由一個線程執行的代碼，前提是程序要正常運行(這裡的正確意思是給出正確的結果)。如果兩個線程(或進程)同時在臨界段內執行代碼，那麼程序可能不再具有正確的行為。
## 只是增加一個變量是臨界區嗎？
可能。變量的遞增(`i++`)有三個單獨的步驟:將內存內容複製到 CPU 寄存器。增加 CPU 中的值。將新值存儲在內存中。如果內存位置只被一個線程訪問(例如下面的自動變量`i`)，那麼就不可能存在競爭條件，也不可能存在與`i`相關的臨界區。但是`sum`變量是一個全局變量，可以被兩個線程訪問。有可能兩個線程同時嘗試增加變量。
```cpp
#include <stdio.h>
#include <pthread.h>
// 使用 -pthread 編譯
// gcc -o ex1 ex1.c  -lpthread
// ./ex1

int sum = 0; //shared

void *countgold(void *param)
{
    int i; //至每個線程
    for (i = 0; i < 10000000; i++)
    {
        sum += 1;
    }
    return NULL;
}

int main()
{
    pthread_t tid1, tid2;
    pthread_create(&tid1, NULL, countgold, NULL);
    pthread_create(&tid2, NULL, countgold, NULL);

    //等待兩個線程都完成：
    pthread_join(tid1, NULL);
    pthread_join(tid2, NULL);

    printf("ARRRRG sum is %d\n", sum);
    return 0;
}
```
上面代碼的典型輸出是`ARGGGH sum is 8140268`，每次程序運行時都會打印不同的輸出，因為存在競爭條件;代碼不會阻止兩個線程同時讀寫`sum`。例如，兩個線程都將`sum`的當前值複製到運行每個線程的CPU中(讓我們選擇123)。兩個線程都為自己的副本加1。兩個線程都回寫值 (124) 。如果線程在不同的時間訪問了總和，那麼計數將是 125。
* 我們可以為上述程序的輸出提供一個上限和一個下限嗎？
## 如何確保一次只有一個線程可以訪問全局變量？
你指得是，“幫助 - 我需要一個互斥鎖！”如果一個線程當前在臨界區中，我們希望另一個線程等待第一個線程完成。為此，我們可以使用互斥鎖（互斥的簡稱）。
對於簡單的例子，我們需要添加的最少代碼只有三行：
```cpp
pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER; // 全局變量
pthread_mutex_lock(&m);   // 臨界區的開始
pthread_mutex_unlock(&m); // 臨界區的結束
```
一旦我們完成了互斥鎖，我們還應該調用`pthread_mutex_destroy(&m)`。注意，只能銷毀未鎖定的互斥鎖。在一個已銷毀的鎖上調用 destroy，初始化一個已初始化的鎖，鎖定一個已經鎖定的鎖，解鎖一個未鎖定的鎖等等都是不支持的(至少對於默認的互斥鎖)，並且通常會導致未定義的行為。
## 如果我鎖定互斥鎖，它會停止所有其他線程嗎？
不，其他線程會繼續。只有當一個線程試圖鎖定一個已經鎖定的互斥對象時，該線程才需要等待。一旦原始線程解鎖了互斥鎖，第二個(正在等待的)線程將獲得鎖並能夠繼續。
## 還有其他方法可以創建互斥鎖嗎？
是的。 可以使用 macro `PTHREAD_MUTEX_INITIALIZER` 但只能用於全局('靜態')變量。` m = PTHREAD_MUTEX_INITIALIZER`相當於更通用的`pthread_mutex_init(&m,NULL)`。初始化版本包含一些選項，以換取額外的錯誤檢查和高級共享選項。
```cpp
pthread_mutex_t *lock = malloc(sizeof(pthread_mutex_t)); 
pthread_mutex_init(lock, NULL);
//之後
// 我們必須在執行中具有相同數量的解鎖和鎖定
pthread_mutex_destroy(lock);
free(lock);
```
關於 `init `和 `destroy `的注意事項：
* 執行 init / destroy 的多個線程具有未定義的行為 
* 銷毀鎖定的互斥鎖具有未定義的行為 
* 基本上嘗試保持一個線程初始化互斥鎖和一個並且只有一個線程銷毀互斥鎖的模式。
# 互斥問題
## 那麼 `pthread_mutex_lock `會在其他線程讀取相同的變量時停止它們嗎？
不。互斥鎖不是那麼智能——它適用於代碼（線程），而不是數據。只有當另一個線程對鎖定的互斥鎖調用 `lock `時，另一個線程才需要等到互斥鎖解鎖。
考慮
```cpp
int a;
pthread_mutex_t m1 = PTHREAD_MUTEX_INITIALIZER;
pthread_mutex_t m2 = PTHREAD_MUTEX_INITIALIZER;

// 之後
// 線程 1
pthread_mutex_lock(&m1);
a++;
pthread_mutex_unlock(&m1);

// 線程 2
pthread_mutex_lock(&m2);
a++;
pthread_mutex_unlock(&m2);
```
仍然會導致競爭條件。
## 我可以在 fork 之前創建互斥鎖嗎？
是的 - 但是子進程和父進程不會共享虛擬內存，並且每個進程都有一個相互獨立的互斥鎖
（進一步說明：有使用共享內存的高級選項，如果使用正確的選項創建並使用共享內存段，則允許子級和父級共享互斥鎖。參見 [stackoverflow 範例](https://stackoverflow.com/questions/19172541/procs-fork-and-mutexes)）
## 如果一個線程鎖定互斥鎖，另一個線程可以解鎖它嗎？
不可以。同一個線程必須解鎖它。
## 我可以使用兩個或多個互斥鎖嗎 ?
是的!事實上，通常每個需要更新的數據結構都有一個鎖。

如果您只有一個鎖，那麼在兩個線程之間可能會出現不必要的鎖爭用。例如，如果兩個線程正在更新兩個不同的計數器，則可能不需要使用相同的鎖。

然而，簡單地創建許多鎖是不夠的:能夠推理臨界區是很重要的，例如，重要的是一個線程不能讀取兩個數據結構時，他們正在更新，暫時處於不一致的狀態。
## 調用鎖定和解鎖是否有任何開銷？
調用 `pthread_mutex_lock `和 `_unlock `有少量開銷；然而，這是您為正常運行的程序付出的代價！
## 最簡單的完整範例？
```cpp
#include <stdio.h>
#include <pthread.h>

// 使用 -pthread 編譯
// 創建一個準備被鎖定的互斥鎖!
pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;

int sum = 0;

void *countgold(void *param) {
    int i;
    
    // 鎖定互斥鎖的同一線程必須解鎖它
    // 臨界區只是 'sum += 1'
    // 但是鎖定和解鎖一百萬次 
    // 在這個簡單的答案中有很大的開銷
    
    pthread_mutex_lock(&m);

    // 其他調用 lock 的線程必須等到我們調用 unlock

    for (i = 0; i < 10000000; i++) {
	sum += 1;
    }
    pthread_mutex_unlock(&m);
    return NULL;
}

int main() {
    pthread_t tid1, tid2;
    pthread_create(&tid1, NULL, countgold, NULL);
    pthread_create(&tid2, NULL, countgold, NULL);

    //等待兩個線程完成：
    pthread_join(tid1, NULL);
    pthread_join(tid2, NULL);

    printf("ARRRRG sum is %d\n", sum);
    return 0;
}
```
在上面的代碼中，線程在進入之前獲得了計數室的鎖。臨界區只是` sum += 1 `所以以下版本也是正確的，但速度較慢 -
```cpp
    for (i = 0; i < 10000000; i++) {
        pthread_mutex_lock(&m);
        sum += 1;
        pthread_mutex_unlock(&m);
    }
    return NULL;
}
```
這個過程運行得較慢，因為我們對互斥鎖進行了一百萬次的鎖定和解鎖，這是非常昂貴的——至少與遞增變量相比是如此。 (在這個簡單的例子中，我們實際上並不需要線程——我們可以把線程加起來兩次!)一個更快的多線程示例是使用一個自動(局部)變量添加 100 萬，然後在計算循環結束後將其添加到共享總數中:
```cpp
    int local = 0;
    for (i = 0; i < 10000000; i++) {
       local += 1;
    }

    pthread_mutex_lock(&m);
    sum += local;
    pthread_mutex_unlock(&m);

    return NULL;
}
```
## 如果我忘記解鎖會發生甚麼事？
死結！我們稍後會討論死鎖，但是如果被多個線程調用，這個循環有什麼問題。
```cpp
while (not_stop) {
    // stdin 可能不是線程安全的
    pthread_mutex_lock(&m);
    char *line = getline(...);
    if (rand() % 2) { /* 隨機跳行 */
         continue;
    }
    pthread_mutex_unlock(&m);
    
    process_line(line);
}
```
## 我什麼時候可以銷毀互斥鎖？
您只能銷毀未鎖定的互斥鎖。
## 我可以將 pthread_mutex_t 複製到新的內存位置嗎？
不，不支持將互斥鎖的字節複製到新的記憶體位置然後使用該副本。
## 互斥鎖的簡單實現會是什麼樣的？
下面是一個簡單的(但不正確的)建議。 `unlock `函數只是解鎖互斥鎖並返回。 lock 函數首先檢查鎖是否已經鎖定。如果它當前被鎖定，它將繼續檢查，直到另一個線程解鎖了互斥鎖。
```cpp
// Version 1 (錯誤的!)
// 假設 `locked` 變量是 `bool`
// 與多處理器機器相比，這種行為在單處理器機器上有何不同？

void lock(mutex_t *m) {
    while(m->locked) { /*鎖定？沒關係 - 只需循環並再次檢查！*/ }
    // 如果我們再進行一次檢查，例如 
    // 在單個 CPU 上 ??在多個 CPU 上？？
    if ( m->locked != 0 ) 
    {
        m->locked = 1;  
    }
    // or 
    // m->locked = 正確;
}

void unlock(mutex_t *m) {
    m->locked = 0;
    // or
    // m->locked = 錯誤;

}
```
版本1使用了'busy-waiting'(不必要地浪費CPU資源)，但是有一個更嚴重的問題:我們有一個競爭條件!

如果兩個線程同時調用`lock`，那麼兩個線程都有可能將'm_locked'讀為0。這樣，兩個線程就會認為它們對鎖有獨占訪問權，兩個線程就會繼續運行。哦!

如果許多線程中的一個實際上能夠獲取鎖，調用`unlock`，其他想要 `lock `的線程的行為會是什麼?

我們可以嘗試通過在循環中調用，pthread_yield 來稍微減少 CPU 開銷——[pthread_yield](https://man7.org/linux/man-pages/man3/pthread_yield.3.html)向操作系統建議線程在短時間內不使用 CPU，因此CPU可以分配給等待運行的線程。但不修復競態條件。

為什麼它不修復競態條件?它甚至不是試圖修復它，而是試圖讓代碼運行得更快。

我們需要一個更好的實現-你能工作如何防止競態條件?

## 我該去哪裡找到更多資料?
[玩！](https://cs-education.github.io/sys/#/lessons)閱讀手冊！
* [pthread_mutex_lock man page](https://linux.die.net/man/3/pthread_mutex_lock)
* [pthread_mutex_unlock man page](https://linux.die.net/man/3/pthread_mutex_unlock)
* [pthread_mutex_init man page](https://linux.die.net/man/3/pthread_mutex_init)
* [pthread_mutex_destroy man page](https://linux.die.net/man/3/pthread_mutex_destroy)