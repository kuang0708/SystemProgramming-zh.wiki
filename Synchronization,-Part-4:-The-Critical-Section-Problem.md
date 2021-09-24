# 候選解決方案
## 什麼是臨界區問題？
正如在同步，[第 3 部分](https://github.com/kuang0708/SystemProgramming-zh/wiki/Synchronization%2C-Part-3%3A-Working-with-Mutexes-And-Semaphores):使用互斥和信號量中已經討論過的，我們的代碼中有一些關鍵部分一次只能由一個線程執行。我們把這個要求描述為“互斥”;只有一個線程(或進程)可以訪問共享資源。
在多線程程序中，我們可以使用互斥鎖和解鎖調用來包裝臨界區：
```cpp
pthread_mutex_lock() - 一次允許一個線程！ （其他人將不得不在這裡等待）
... 在這裡做關鍵部分的東西！
pthread_mutex_unlock() - 讓其他等待線程繼續
```
我們將如何實現這些鎖定和解鎖調用？我們可以創建一個確保互斥的算法嗎？不正確的實現如下所示，
```cpp
pthread_mutex_lock(p_mutex_t *m)     { while(m->lock) {}; m->lock = 1;}
pthread_mutex_unlock(p_mutex_t *m)   { m->lock = 0; }
```
乍看之下，代碼似乎可以工作;如果一個線程試圖鎖定互斥鎖，則後面的線程必須等待，直到鎖被清除。然而，這個實現不滿足互斥。讓我們從兩個同時運行的線程的角度來仔細看看這個“實現”。在下表中，時間從上到下

時間| 線程 1 | 線程 2
-----|----------|---------
1 | `while(lock) {}`
2 | | `while(lock) {} ` | 
3 | lock = 1 | lock = 1 |
糟糕!有一個競爭條件。在不幸的情況下，兩個線程都檢查了鎖並讀取了一個假值，因此我們無法繼續。

## 臨界區問題的候選解決方案。
為了簡化討論，我們只考慮兩個線程。注意，這些參數適用於線程和進程，經典的 CS 文獻根據兩個需要對臨界區或共享資源進行獨占訪問(即互斥)的進程來討論這些問題。

啟動標誌表示線程/進程進入臨界區的意圖。

記住，下面列出的偽代碼是一個更大程序的一部分;在進程的生命週期中，線程或進程通常需要多次進入臨界區。所以，假設每個例子都被包裝在一個循環中，在任意的時間內，線程或進程都在處理其他事情。

下面描述的候選解決方案有什麼問題嗎?

```
// 候選 #1
等到你的 flag 變低
提高我的 flag
// 做關鍵部分的東西
降低我的 flag
```
答案:候選解決方案 #1 也存在競爭條件，即它不滿足互斥，因為兩個線程/進程可以讀取對方的標誌值(=降低)並繼續。

這表明我們應該在檢查其他線程的標誌之前升起該標誌——這是下面的候選解決方案#2。

```
// Candidate #2
提高我的 flag
等到你的 flag 變低
// 做關鍵部分的東西
降低我的 flag
```
候選 #2 滿足互斥 - 兩個線程不可能同時在臨界區內。然而，這段代碼遇到了死結！假設兩個線程希望同時進入臨界區：

時間| 線程 1 | 線程 2
-----|----------|---------
1 | 提高 flag
2 | | 提高 flag
3 | 等待... | 等待...
哎呀，兩個線程/進程現在都在等待另一個線程/進程降低它們的標誌。任何人都不會進入臨界區，因為現在兩者都被永遠卡住了！

這表明我們應該使用基於回合的變量來嘗試確定誰應該繼續。

## 回合製解決方案
以下候選解決方案 #3 使用基於回合的變量禮貌地允許一個線程然後另一個線程繼續
```cpp
// Candidate #3
等到輪到我的是 myid
// 做關鍵部分的東西
turn = yourid
```
候選 #3 滿足互斥(每個線程或進程獨占訪問臨界區)，但是兩個線程/進程必須採用嚴格的基於回合的方法來使用臨界區 ;即，他們被迫進入一個交替的臨界區訪問模式。例如，如果線程 1 希望每毫秒讀取一個 hashtable ，但另一個線程每秒鐘都要寫入一個 hashtable ，那麼讀線程必須再等待 999ms 才能再次從哈希表讀取數據。這個“解決方案”是無效的，因為我們的線程應該能夠取得進展，並進入臨界區，如果沒有其他線程目前在臨界區。
## 關鍵部分問題的解決方案所需的屬性？

在求解臨界截面問題時，我們希望得到三個主要的性質

* 互斥——線程/進程獲得獨占訪問;其他的必須等到它離開臨界區。
* 有界等待——如果線程/進程必須等待，那麼它應該只需要等待有限的時間(不允許無限的等待時間!)有界等待的確切定義是，在給定進程進入臨界區之前，任何其他進程進入臨界區的次數都有一個上限(非無限)。
* 進展-如果沒有線程/進程在臨界區，那麼線程/進程應該能夠繼續(取得進展)而不必等待。

 帶著這些想法，讓我們看看另一種候選解決方案，即只在兩個線程同時需要訪問時才使用回合製標記。
## 轉動和標記解決方案
以下是 CSP 的正確解決方案嗎？
```
\\ Candidate #4
提高我的 flag
如果你的 flag 上升了 , 等待直到換我
// 做關鍵部分的東西
turn = yourid
降低我的 flag
```
一名教師和另一名計算機科學系成員最初是這麼認為的!然而，分析這些解決方案是棘手的。甚至關於這個特定主題的同行評議的論文也包含了錯誤的解決方案!乍看之下，它似乎滿足了互斥、有界等待和進程:回合製標誌只在平局的情況下使用(所以允許進程和有界等待)，互斥似乎得到了滿足。然而……也許你能找到一個反例?

候選線程#4失敗，因為線程沒有等到其他線程降低它們的標誌。經過一些思考(或靈感)，可以創建以下場景來演示如何不滿足互斥。

假設第一個線程運行這段代碼兩次(因此 turn 標誌現在指向第二個線程)。當第一個線程仍然在 Critical Section 內時，第二個線程到達。第二個線程可以立即繼續進入臨界區!

時間 | 次數 | 線程 #1 | 線程 #2
-----|------|-----------|----------
1| 2 | 提升我的 flag | 
2| 2 | 如果我的 flag 提升了, 等待直到換我 | 提升我的 flag  
3| 2 | // 做一些關鍵的部分 | 如果我的 flag 提升了, 等待直到換我(對!) 
4| 2 | // 做一些關鍵的部分 | // 做一些關鍵的部分 - OOPS 

# 工作解決方案
## 彼得森的解決方案是什麼？
彼得森於 1981 年在一篇 2 頁的論文中發表了他的新穎且非常簡單的解決方案。 下面顯示了他的算法的一個版本，它使用了共享變量 `turn `：
```
\\ 候選方案 #5
提高我的 flag
turn = your_id
等待直到你的 flag 提高且換你 your_id 的時候
// 做一些關鍵的部分
降低我的 flag
```
等效的虛擬碼 C 版本如下。
```cpp
\\ Candidate #5
bool flag1, flag2  //最初都是假的
int flag = 1

thread1:                          thread2:
  flag1 = true                      flag2 = true
  turn = 2                          turn = 1
  while(flag2 && turn == 2) {}      while(flag1 && turn == 1) {}
  Critical Section                  Critical Section
  flag1 = false                     flag2 = false
```
該解決方案滿足互斥、有界等待和進度。如果線程#2已經將turn設置為 1，並且當前處於臨界區。線程 #1 到達後，將回合設置回 2，現在等待線程 2 降低標誌。

在Wikipedia上討論了 Peterson's  實現的類似 C 語言版本[這裡](https://en.wikipedia.org/wiki/Peterson%27s_algorithm#The_algorithm)

鏈接到 Peterson 的原始文章 pdf：[G. L. Peterson: "Myths About the Mutual Exclusion Problem", Information Processing Letters 12(3) 1981, 115–116](https://dl.acm.org/doi/10.1145/945526.945527)
## Peterson 的解決方案是第一個解決方案嗎？
不，Dekkers 算法 (1962) 是第一個可證明正確的解決方案。該算法的一個版本如下。
```
提高我的 flag
while(你的 flag 已經提高了) :
   如果是輪到你贏 :
     降低我的 flag
     等待直到我的時候
     提高我的 flag
// 關鍵部分的東西
輪到你贏
降低我的 flag
```
請注意，無論循環是迭代 0 、一次還是多次，進程的標誌都在臨界段期間被觸發。此外，該標誌可以解釋為進入臨界區的直接意圖。只有當另一個進程也觸發了這個標誌時，一個進程才會延遲，降低他們的意圖標誌並等待。
## 我可以在 C 或編譯器中實現 Peterson 的（或 Dekkers）演算法嗎？
是的，即使在今天，只要稍微搜索一下，就可以找到它用於特定的簡單移動處理器的生產: Peterson 的算法被用於實現 Tegra 移動處理器(Nvidia 的一個系統級ARM進程和 GPU 核心)的底層 Linux 內核鎖。
[https://android.googlesource.com/kernel/tegra.git/+/android-tegra-3.10/arch/arm/mach-tegra/sleep.S#58](https://android.googlesource.com/kernel/tegra.git/+/android-tegra-3.10/arch/arm/mach-tegra/sleep.S#58)

但是，通常情況下，如果另一個內核更新了共享變量，CPU 和 C 編譯器可以重新排序 CPU 指令，或者使用特定於 CPU 內核的本地緩存值。因此，對於大多數平台來說，C 實現的簡單偽代碼太幼稚了。你現在可以停止閱讀了。

哦……你決定繼續閱讀。哦，龍來了!別說我們沒警告過你。考慮到這個高級和粗糙的話題，但(劇透警告)一個幸福的結局。

考慮以下代碼，
```cpp
while(flag2 ) { /* 繁忙的循環 - 再繞一圈 */
```
高效的編譯器會推斷`flag2`變量在循環中從未改變，因此可以將測試優化為`while(true)`使用`volatile`在某種程度上可以防止編譯器的這種優化。

獨立指令可以由優化編譯器重新排序，也可以在運行時由 CPU 無序執行優化重新排序。這些複雜的優化，如果代碼需要修改和檢查變量和一個精確的順序。

一個相關的挑戰是 CPU 核心包含一個數據緩存來存儲最近讀過或修改過的主內存值。修改後的值不能立即寫入主存或從內存中重新讀取。因此，數據更改，比如上面例子中的標誌和 turn 變量的狀態，可能不會在兩個 CPU 代碼之間共享。

但結局是圓滿的。幸運的是，現代硬件使用“內存柵欄”(也稱為內存屏障) CPU 指令來解決這些問題，以確保主內存和 CPU 的緩存處於合理和一致的狀態。更高級別的同步原語，如`pthread_mutex_lock`，將調用這些 CPU 指令作為其實現的一部分。因此，在實踐中，用互斥鎖和解鎖調用包圍臨界區就足以忽略這些低級問題。

高級進一步閱讀:我們推薦下面的網頁文章，討論在 x86 進程上實現 Peterson 的算法，以及關於內存屏障的linux 文檔。

[http://bartoszmilewski.com/2008/11/05/who-ordered-memory-fences-on-an-x86/](https://bartoszmilewski.com/2008/11/05/who-ordered-memory-fences-on-an-x86/)

[https://elixir.bootlin.com/linux/latest/source/Documentation/memory-barriers.txt](https://elixir.bootlin.com/linux/latest/source/Documentation/memory-barriers.txt)

# 硬件解決方案
## 您將如何在硬件中實現臨界區問題？
```
disable_interrupts
// 臨界區代碼
enable_interrupts
```
如果中斷被禁用，那麼當前線程就不能被中斷!即 CPU 指令的關鍵部分將完成。

然而，今天的大多數係統都有一個以上的 CPU 核心，禁用中斷是一個特權指令——所以上面的技術很少是合適的。

相反，假設 CPU 為我們提供了一個特殊的原子指令`__exch`，它在兩個內存位置交換值。我們可以通過使用下面的偽代碼實現互斥鎖來支持臨界區。

```cpp
my_mutex_init(int* m)  { *m= 0; }

my_mutex_lock(int* m) {
  for(int q = 1; q ; ) {  __exch(&m , &q); }
} // 當它返回時，可以安全地進入您的臨界區

// 關鍵部分完成後，調用解鎖...
my_mutex_unlock(int* m)  { *m= 0; }
```
交換指令必須是原子的，也就是說，它表現為單個不可中斷和不可分割的指令。例如，如果兩個線程同時調用`my_mutex_lock`(然後是__exch)，那麼一個線程將收到一個值為 0 的值，而另一個線程將鬆開並獲得更新的值1(因此將繼續輪詢)。

## 我們如何在真實硬件上真正實現臨界區問題？ （進階主題）
這裡詳細介紹了使用 C11 原子的完整解決方案（這是一個自旋鎖互斥鎖，[futex ](https://locklessinc.com/articles/mutex_cv_futex/)實現可以在網上找到）。
```cpp
typedef struct mutex_{
    atomic_int_least8_t lock;
    pthread_t owner;
} mutex;

#define UNLOCKED 0
#define LOCKED 1
#define UNASSIGNED_OWNER 0

int mutex_init(mutex* mtx){
    if(!mtx){
        return 0;
    }
    atomic_init(&mtx->lock, UNLOCKED); // 不是線程安全的，用戶必須注意這一點
    mtx->owner = UNASSIGNED_OWNER;
    return 1;
}
```
這是初始化代碼，這裡沒什麼特別的。我們將互斥鎖的狀態設置為已解鎖，並將所有者設置為已鎖定。
```cpp
int mutex_lock(mutex* mtx){
    int_least8_t zero = UNLOCKED;
    while(!atomic_compare_exchange_weak_explicit
            (&mtx->lock, 
             &zero, 
             LOCKED,
             memory_order_acq_rel,
             memory_order_relaxed)){
        zero = UNLOCKED;
        sched_yield(); //使用系統調用提高調度速度
    }
    //我們現在有鎖了！！！
    mtx->owner = pthread_self();
    return 1;
}
```
呵!這段代碼是做什麼的?首先，它初始化一個變量，我們將它保持為未鎖定狀態。 [Atomic Compare and Exchange](https://en.wikipedia.org/wiki/Compare-and-swap)是大多數現代架構都支持的指令(在 x86 上是` lock cmpxchg`)。此操作的虛擬碼如下所示
```cpp
int atomic_compare_exchange_pseudo(int* addr1, int* addr2, int val){
    if(*addr1 == *addr2){
        *addr1 = val;
        return 1;
    }else{
        *addr2 = *addr1;
        return 0;
    }
}
```
但它是在一個不可中斷的操作中完成的。弱的部分是什麼意思?原子指令也容易出現錯誤，這意味著這些原子函數有兩個版本，強部分和弱部分，強保證成功或失敗，而弱可能失敗。我們使用 weak 是因為 weak 更快，而且處於循環中!這意味著，即使它更頻繁地失敗，我們也可以接受，因為無論如何，我們都會繼續旋轉。

內存訂單是怎麼回事?我們之前還在說記憶圍欄呢，這就是!我們不會詳細說明，因為這超出了本課程的範圍，但不在[本文](https://gcc.gnu.org/wiki/Atomic/GCCMM/AtomicSync)的範圍內。

在 while 迴圈中，我們沒有抓住鎖!我們把 0 重置為解鎖狀態，然後睡一會兒。當我們醒來的時候，我們再試著去搶鎖。一旦我們成功交換，我們就進入了臨界區!我們將互斥鎖的所有者設置為 unlock 方法的當前線程，並返回 successful。

這如何保證互斥，當使用原子時，我們不完全確定!但是在這個簡單的示例中，我們可以這樣做，因為能夠成功地期望鎖為 UNLOCKED(0) 並將其交換為 LOCKED(1) 狀態的線程被認為是贏家。我們如何實現解鎖?

```cpp
int mutex_unlock(mutex* mtx){
    if(unlikely(pthread_self() != mtx->owner)){
        return 0; //如果您不是所有者，則無法解鎖互斥鎖
    }
    int_least8_t one = 1;
    mtx->owner = UNASSIGNED_OWNER;
    //臨界區在此原子之後結束
    //這也可能會失敗，但這比較好
    if(!atomic_compare_exchange_strong_explicit(
                &mtx->lock, 
                &one, 
                UNLOCKED,
                memory_order_acq_rel,
                memory_order_relaxed)){
        //互斥鎖從一開始就沒有被鎖定
        return 0;
    }
    return 1;
}
```
為了滿足 api，你不能解鎖互斥鎖，除非你是它的擁有者。然後取消對互斥鎖所有者的賦值，因為臨界段在原子段之後結束。我們想要一個強大的交換，因為我們不想阻塞(pthread_mutex_unlock 不會阻塞)。我們期望互斥鎖被鎖定，並將其交換為解鎖。如果交換成功，則解鎖互斥鎖。如果交換不是，那就意味著互斥鎖是未鎖定的，我們嘗試將它從未鎖定切換到未鎖定，保持 unlock 的非阻塞狀態。