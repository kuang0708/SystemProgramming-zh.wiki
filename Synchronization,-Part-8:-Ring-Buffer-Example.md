## 什麼是 ring buffer?
ring buffer 是一種簡單的、通常固定大小的存儲機制，在這種機制中，連續的內存被當作循環處理，兩個索引計數器跟踪當前隊列的開始和結束。由於數組索引不是循環的，當移動到陣列的末端時，索引計數器必須繞圈為零。當數據被添加(入隊)到隊列的前面或從隊列的尾部移除(出隊)時，buffer 中的當前項就會形成一個看起來是繞軌道運行的列車![](https://raw.githubusercontent.com/wiki/angrave/SystemProgramming/RingBuffer-Angrave2014-1024x768.png)
下面展示了一個簡單的(單線程)實現。注意， enqueue 和 dequeue 並不會防止底流或溢出——當隊列滿時可以添加一個項目，當隊列空時可以刪除一個項目。例如，如果我們向隊列中添加20個整數(1,2,3…)，並且沒有從隊列中取出任何項，那麼 `17,18,19,20` 的值就會覆蓋` 1,2,3,4`。我們現在不會修復這個問題，相反，當我們創建多線程版本時，我們將確保排隊和出隊列的線程分別被阻塞，而 ring buffer 是滿的或空的。
```cpp
void *buffer[16];
int in = 0, out = 0;

void enqueue(void *value) { /* 將一項添加到隊列的前面*/
  buffer[in] = value;
  in++; /* 為下一次推進索引 */
  if (in == 16) in = 0; /* 環繞! */
}

void *dequeue() { /* 將一項移到隊列的末尾。*/
  void *result = buffer[out];
  out++;
  if (out == 16) out = 0;
  return result;
}
```
## 實現 Ring Buffer 的陷阱是什麼？
很容易將 enqueue 或 dequeue 方法寫成以下緊湊形式( N 是緩衝區的容量，例如 16 ):
```cpp
void enqueue(void *value)
  b[ (in++) % N ] = value;
}
```
這個方法看起來可以工作(通過簡單的測試等)，但包含一個微妙的錯誤。如果有足夠多的 enqueue 操作(略多於 20 億 )，`in`的int值將溢出並變為負數!模(或“餘數”)運算符`%`保留了符號。因此，例如，您可能最終會寫成`b[-14]`!

如果 N 為 2^x(16,32,64，…)，則緊湊形式使用位掩碼是正確的。
```cpp
b[ (in++) & (N-1) ] = value;
```
此 buffer 還不能防止緩衝區下溢或上溢。為此，我們將轉向我們的多線程嘗試，它將阻塞一個線程，直到有空間或至少有一個項目要刪除。
## 查多線程實現的正確性（範例 1）
下面的代碼是一個錯誤的實現。會發生什麼呢?`enqueue`列和/或`dequeue `隊列會阻塞嗎?互斥是否滿足?緩衝器能下溢嗎?緩衝區會溢出嗎?為了清晰起見，`pthread_mutex`被縮短為`p_m`，並且我們假設 sem_wait 不能被中斷
```cpp
#define N 16
void *b[N]
int in = 0, out = 0
p_m_t lock
sem_t s1,s2
void init() { 
    p_m_init(&lock, NULL)
    sem_init(&s1, 0, 16)
    sem_init(&s2, 0, 0)
}

enqueue(void *value) {
    p_m_lock(&lock)

    // 提示：等待零。遞減和回傳
    sem_wait( &s1 ) 
 
    b[ (in++) & (N-1) ] = value

    // 提示：遞增。會喚醒一個等待的線程
    sem_post(&s1) 
    p_m_unlock(&lock)
}
void *dequeue(){
    p_m_lock(&lock)
    sem_wait(&s2)
    void *result = b[(out++) & (N-1) ]
    sem_post(&s2)
    p_m_unlock(&lock)
    return result
}
```
## 分析
在繼續閱讀之前，看看你能找到多少錯誤。然後確定如果線程調用 enqueue 和 dequeue 方法會發生什麼。

* enqueue 方法在同一個信號量(s1)上等待和發布，類似的還有 queue 和(s2)，即先減小信號量的值，然後立即增加信號量的值，因此到函數結束時，信號量的值沒有變化!
* s1 的初始值是 16 ，因此信號量永遠不會減少到零——如果環形緩衝區已滿，enqueue 不會阻塞——所以可能會溢出。
* s2 的初始值為 0，因此調用 dequeue 總是會阻塞，永遠不會返回!
* 互斥鎖和sem_wait的順序將需要交換(但是這個例子是如此的糟糕，以至於這個 bug 沒有效果!)
## 檢查多線程實現的正確性（範例 1）
下面的代碼是一個錯誤的實現。會發生什麼呢? `enqueue `隊列和/或`dequeue`隊列會阻塞嗎?互斥是否滿足?緩衝器能下溢嗎?緩衝區會溢出嗎?為了清晰起見，`pthread_mutex`被縮短為`p_m`，並且我們假設sem_wait不能被中斷。
```cpp
void *b[16]
int in = 0, out = 0
p_m_t lock
sem_t s1, s2
void init() {
    sem_init(&s1,0,16)
    sem_init(&s2,0,0)
}

enqueue(void *value){

 sem_wait(&s2)
 p_m_lock(&lock)

 b[ (in++) & (N-1) ] = value

 p_m_unlock(&lock)
 sem_post(&s1)
}

void *dequeue(){
  sem_wait(&s1)
  p_m_lock(&lock)
  void *result = b[(out++) & 15]
  p_m_unlock(&lock)
  sem_post(&s2)

  return result;
}
```
## 分析
* s2的初始值是0。因此，即使緩衝區是空的，enqueue也會在第一次調用sem_wait時阻塞!
* s1的初始值是16。因此，即使緩衝區是空的，dequeue也不會在第一次調用sem_wait時阻塞。 dequeue方法將返回無效數據。
* 代碼不滿足互斥;兩個線程可以 `in `和 `out `同時修改!代碼似乎使用了互斥鎖。不幸的是，鎖從未使用`pthread_mutex_init()`或`PTHREAD_MUTEX_INITIALIZER`進行初始化——因此鎖可能無法工作(`pthread_mutex_lock`可能什麼都不做)
## Ring buffer的正確實現
虛擬碼(`pthread_mutex`縮寫為`p_m`等)如下所示。

由於互斥鎖存儲在全局(靜態)內存中，可以使用`PTHREAD_MUTEX_INITIALIZER`對它進行初始化。如果我們已經在堆上為互斥對象分配了空間，那麼我們將使用`pthread_mutex_init(ptr, NULL)`
```cpp
#include <pthread.h>
#include <semaphore.h>
// N 一定會是 2^i
#define N (16)

void *b[N]
int in = 0, out = 0
p_m_t lock = PTHREAD_MUTEX_INITIALIZER
sem_t countsem, spacesem

void init() {
  sem_init(&countsem, 0, 0)
  sem_init(&spacesem, 0, 16)
}
```
Enqueue 方法如下所示。注意:

鎖只在臨界段(訪問數據結構)期間持有。
一個完整的實現需要防止由 POSIX 信號引起的`sem_wait`的早期返回。
```cpp
enqueue(void *value){
 // 如果沒有剩餘空間，請等待：
 sem_wait( &spacesem )

 p_m_lock(&lock)
 b[ (in++) & (N-1) ] = value
 p_m_unlock(&lock)

 // 增加項目數的計數
 sem_post(&countsem)
}
```
`dequeue`隊列的實現如下所示。請注意`enqueue`的同步調用的對稱性。在這兩種情況下，如果空格數或項數為零，函數首先等待。
```cpp
void *dequeue(){
  // 如果 buffer 中沒有項目，則等待
  sem_wait(&countsem)

  p_m_lock(&lock)
  void *result = b[(out++) & (N-1)]
  p_m_unlock(&lock)

  // 增加空格數的計數
  sem_post(&spacesem)

  return result
}
```
## 深思熟慮
* 如果交換 `pthread_mutex_unlock `和 `sem_post `調用的順序會發生什麼？ 
* 如果 `sem_wait `和 `pthread_mutex_lock `調用的順序交換會發生什麼？