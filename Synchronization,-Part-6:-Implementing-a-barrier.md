## 如何在繼續下一步之前等待 N 個線程到達某個點？

假設我們想要執行一個有兩個階段的多線程計算，但是在第一階段完成之前我們不想進入第二階段。

我們可以使用一種叫做屏障的同步方法。當一個線程達到一個障礙時，它將在障礙處等待，直到所有線程都達到障礙，然後它們將一起進行。

把它想像成和朋友們一起去遠足。你們同意在每個山頂等對方(並且在心裡記下你們小組有多少人)。假設你是第一個到達第一個山頂的人。你在山頂等你的朋友。一個接一個地，他們會到達頂端，但沒有人會繼續，直到你小組的最後一個人到達。一旦他們這樣做了，你們就可以繼續了。

Pthreads有一個實現此功能的函數`pthread_barrier_wait`()。您需要聲明一個`pthread_barrier_t`變量，並使用`pthread_barrier_init`()初始化它。 `pthread_barrier_init() 將參與屏障的線程數作為參數。[這是一個例子。](https://github.com/angrave/SystemProgramming/wiki/Sample-program-using-pthread-barriers)

現在讓我們實現我們自己的屏障，並使用它來使所有線程在大型計算中保持同步。

```cpp
double data[256][8192]

1 Threads do first calculation (使用和更改數據中的值)

2 障礙！在繼續之前等待所有線程完成第一次計算

3 線程進行第二次計算（使用和更改數據中的值）
```
線程函數有四個主要部分—

```cpp
void *calc(void *arg) {
    /* 做我的第一次計算 */
    /* 我是最後一個完成的線程嗎？如果是這樣，喚醒所有其他線程！ */
    /* 否則等到其他線程完成第一部分 */
    /* 做我的第二次計算 */
}
```
我們的主線程將創建 16 個線程，我們將把每個計算分成 16 個單獨的部分。每個線程將被賦予一個唯一的值(0,1,2，..15)，所以它可以在自己的塊上工作。因為(void*)類型可以保存小整數，所以我們將`i`的值轉換為void指針。
```cpp
#define N (16)
double data[256][8192];
int main() {
    pthread_t ids[N];
    for (int i = 0; i < N; i++)  
        pthread_create(&ids[i], NULL, calc, (void *) i);
```
請注意，我們永遠不會將此指針值取消引用為實際內存位置 - 我們只會將其直接轉換回整數：

```cpp
void *calc(void *ptr) {
// 線程 0 將在 0..15 行上工作，線程 1 將在 16..31 行上工作
    int x, y, start = N * (int) ptr;
    int end = start + N; 
    for (x = start; x < end; x++) for (y = 0; y < 8192; y++) { /* 做計算 #1 */ }
```

計算 1 完成後，我們需要等待較慢的線程（除非我們是最後一個線程！）。因此，跟踪到達我們的障礙又名“檢查點”的線程數：

```cpp
// 全區域的: 
int remain = N;


// 計算 #1 代碼後：:
remain--; // 我們完成了
if (remain == 0) { /*我是最後一個！ - 是時候讓大家起床了！*/ }
else {
    while (remain != 0) { /* 自旋自旋*/ }
}
```

然而，上面的代碼有一個競爭條件(兩個線程可能試圖減少剩餘)，並且循環是一個繁忙的循環。我們可以做得更好!讓我們使用一個條件變量，然後我們將使用廣播/信號函數來喚醒沉睡的線程。

提醒一下，條件變量類似於房子!線程在那裡休眠(`pthread_cond_wait`)。您可以選擇喚醒一個線程(`pthread_cond_signal`)或所有線程(`pthread_cond_broadcast`)。如果當前沒有線程在等待，那麼這兩個調用將不起作用。

條件變量的版本通常非常類似於繁忙循環的不正確解決方案，我們將在下面展示。首先，讓我們添加一個互斥和條件全局變量，不要忘記在`main `中初始化它們…

```cpp
//全區域變量
pthread_mutex_t m;
pthread_cond_t cv;

int main() {
    pthread_mutex_init(&m, NULL);
    pthread_cond_init(&cv, NULL);
```
我們將使用互斥鎖來確保一次只`remain`一個線程修改。最後到達的線程需要喚醒所有休眠的線程 - 所以我們將使用 `pthread_cond_broadcast(&cv)` 而不是 `pthread_cond_signal`

```cpp
pthread_mutex_lock(&m);
remain--; 
if (remain == 0) { pthread_cond_broadcast(&cv); }
else {
    while (remain != 0) { pthread_cond_wait(&cv, &m); }
}
pthread_mutex_unlock(&m);
```
當一個線程進入`pthread_cond_wait`時，它會釋放互斥鎖並進入休眠狀態。在未來的某個時刻，它會被喚醒。一旦我們將一個線程從休眠狀態帶回來，在返回之前，它必須等待，直到它可以鎖定互斥鎖。請注意，即使一個熟睡的線程提前醒來，它也會檢查 while 迴圈條件，並在必要時重新進入 wait。

上面的障礙是不可重用的意思是，如果我們把它放入任何舊的計算循環中，代碼很有可能會遇到這樣的情況:障礙要麼死鎖，要麼線程更快地進行一次迭代。考慮一下如何使上述 barrier 可重用，這意味著如果多個線程在循環中調用`barrier_wait`，那麼可以保證它們處於相同的迭代中。