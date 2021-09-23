# 線程安全堆棧
## 什麼是原子操作？
套用維基百科,
>如果一個操作(或一組操作)在系統的其餘部分看來是瞬間發生的，那麼這個操作(或一組操作)就是原子的或不可中斷的。
沒有鎖，只有簡單的 CPU 指令(“從內存中讀取這個字節”)是原子的(不可分割的)。在單個 CPU 系統上，可以臨時禁用中斷(這樣操作序列就不能被中斷)，但實際上原子性是通過使用同步原語實現的，通常是互斥鎖。

變量(' i++ ')的遞增是_not_原子的，因為它需要三個不同的步驟:將位模式從內存複製到 CPU ;使用 CPU 的寄存器執行計算;將位模式複制回存儲器。在這個遞增序列期間，另一個線程或進程仍然可以讀取舊值，當遞增序列完成時，對同一內存的其他寫操作也將被覆蓋。
## 如何使用互斥鎖使我的數據結構線程安全
注意，這只是一個介紹——編寫高性能線程安全數據結構需要自己的書！這是一個非線程安全的簡單數據結構（堆棧）：
```cpp
// 一個簡單的固定大小的堆棧（版本 1 )
#define STACK_SIZE 20
int count;
double values[STACK_SIZE];

void push(double v) { 
    values[count++] = v; 
}

double pop() {
    return values[--count];
}

int is_empty() {
    return count == 0;
}
```
棧的版本 1 不是線程安全的，因為如果兩個線程同時調用 push 或 pop ，那麼結果或棧可能不一致。例如，假設兩個線程同時調用 pop ，那麼兩個線程都可以讀取相同的值，都可以讀取原始計數值。

為了將其轉換為線程安全的數據結構，我們需要識別代碼的關鍵部分，即代碼的哪些部分每次只能有一個線程。在上面的例子中，`push`,`pop`和`is_empty`函數訪問相同的變量(即內存)和堆棧的所有關鍵部分。

當 `push `(和 `pop`)執行時，數據結構是不一致的狀態(例如計數可能沒有被寫入，因此可能仍然包含原始值)。通過用互斥鎖包裝這些方法，我們可以確保每次只有一個線程可以更新(或讀取)堆棧。

一個候選的“解決方案”如下所示。是正確的嗎?如果沒有，它怎麼會失敗呢?
```cpp
// 線程安全堆棧的嘗試（版本 2）
#define STACK_SIZE 20
int count;
double values[STACK_SIZE];

pthread_mutex_t m1 = PTHREAD_MUTEX_INITIALIZER;
pthread_mutex_t m2 = PTHREAD_MUTEX_INITIALIZER;

void push(double v) { 
    pthread_mutex_lock(&m1);
    values[count++] = v;
    pthread_mutex_unlock(&m1);
}

double pop() {
    pthread_mutex_lock(&m2);
    double v = values[--count];
    pthread_mutex_unlock(&m2);

    return v;
}

int is_empty() {
    pthread_mutex_lock(&m1);
    return count == 0;
    pthread_mutex_unlock(&m1);
}

```
上面的代碼('version 2')至少包含一個錯誤。花點時間看看你是否能找出錯誤併計算出結果。

如果三個線程同時調用 `push() `，鎖`m1`確保在同一時間只有一個線程操作堆棧(兩個線程需要等待，直到第一個線程完成(調用unlock)，然後，第二個線程將被允許繼續進入臨界區，最後，一旦第二個線程完成，第三個線程將被允許繼續)。

類似的參數也適用於p`o`p的並發調用(同時調用)。但是版本2並不阻止 push 和 pop 同時運行，因為`push`和`pop`使用兩個不同的互斥鎖。

在這種情況下，修復方法很簡單——對push和pop函數使用相同的互斥鎖。

代碼有第二個錯誤;`is_empty`將在比較後返回，並且不會為互斥鎖解鎖。然而，錯誤不會立即被發現。例如，假設一個線程調用`is_empty`，第二個線程隨後調用`push`。這個線程將神秘地停止。使用調試器，您可以發現線程被困在`push`方法內部的 lock() 方法中，因為之前的`is_empty`調用從未解鎖鎖。因此，在一個線程上的疏忽會在很晚的時間在任意的其他線程上導致問題。

一個更好的版本顯示如下-
```cpp
// 線程安全堆棧的嘗試（版本 3）
int count;
double values[count];
pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;

void push(double v) { 
  pthread_mutex_lock(&m); 
  values[count++] = v;
  pthread_mutex_unlock(&m);
}
double pop() {
  pthread_mutex_lock(&m);
  double v = values[--count];
  pthread_mutex_unlock(&m);
  return v;
}
int is_empty() {
  pthread_mutex_lock(&m);
  int result= count == 0;
  pthread_mutex_unlock(&m);
  return result;
}
```
版本 3 是線程安全的(我們已經確保了所有關鍵部分的互斥)，但是有兩點需要注意:

* `is_empty`是線程安全的，但它的結果可能已經過時了，也就是說，當線程獲得結果時，堆棧可能不再是空的!

* 沒有防止下溢(在空堆棧上彈出)或溢出(推入已經滿的堆棧)的保護
* 後一點可以用計數信號量來解決。

該實現假定只有一個堆棧。更通用的版本可能包括互斥鎖作為內存結構的一部分，並使用 pthread_mutex_init 初始化互斥鎖。例如,
```cpp
// 支持多個堆棧（每個堆棧都有一個互斥鎖）
typedef struct stack {
  int count;
  pthread_mutex_t m; 
  double *values;
} stack_t;

stack_t* stack_create(int capacity) {
  stack_t *result = malloc(sizeof(stack_t));
  result->count = 0;
  result->values = malloc(sizeof(double) * capacity);
  pthread_mutex_init(&result->m, NULL);
  return result;
}
void stack_destroy(stack_t *s) {
  free(s->values);
  pthread_mutex_destroy(&s->m);
  free(s);
}
// 警告沒有 underflow 或 overflow 檢查！

void push(stack_t *s, double v) { 
  pthread_mutex_lock(&s->m); 
  s->values[(s->count)++] = v; 
  pthread_mutex_unlock(&s->m); }

double pop(stack_t *s) { 
  pthread_mutex_lock(&s->m); 
  double v = s->values[--(s->count)]; 
  pthread_mutex_unlock(&s->m); 
  return v;
}

int is_empty(stack_t *s) { 
  pthread_mutex_lock(&s->m); 
  int result = s->count == 0; 
  pthread_mutex_unlock(&s->m);
  return result;
}
```
使用示例：
```cpp
int main() {
    stack_t *s1 = stack_create(10 /* 最大容量*/);
    stack_t *s2 = stack_create(10);
    push(s1, 3.141);
    push(s2, pop(s1));
    stack_destroy(s2);
    stack_destroy(s1);
}
# 堆棧信號量
## 如果堆棧為空或已滿，如何強制我的線程等待？
使用計數信號量!使用一個計數信號量來跟踪剩餘的空間數，使用另一個信號量來跟踪堆棧中的項數。我們將這兩個信號量稱為'sremain'和'sitems'。記住，如果信號量的計數已經減為0(通過調用sem_post的另一個線程)，則`sem_wait`將等待。
```cpp
// 草稿 #1

sem_t sitems;
sem_t sremain;
void stack_init(){
  sem_init(&sitems, 0, 0);
  sem_init(&sremain, 0, 10);
}


double pop() {
  // 等到至少有一項
  sem_wait(&sitems);
  ...

void push(double v) {
  // 等到至少有一個空間
  sem_wait(&sremain);
  ...
```
Sketch #2 過早地實現了該帖子。另一個在 push 中等待的線程可能會錯誤地嘗試寫入一個完整的堆棧（類似地，一個在 pop() 中等待的線程被允許過早地繼續）
```cpp
// 草稿 #2 (錯誤!)
double pop() {
  // 等到至少有一項
  sem_wait(&sitems);
  sem_post(&sremain); // 錯誤！過早喚醒 pushing() 線程
  return values[--count];
}
void push(double v) {
  // 等到至少有一個空間
  sem_wait(&sremain);
  sem_post(&sitems); // 錯誤！過早喚醒 popping() 線程
  values[count++] = v;
}
```
Sketch 3 實現了正確的信號量邏輯，但您能發現錯誤嗎？
```cpp
// 草稿 #3 (錯誤!)
double pop() {
  // 等到至少有一項
  sem_wait(&sitems);
  double v= values[--count];
  sem_post(&sremain);
  return v;
}

void push(double v) {
  // 等到至少有一個空間
  sem_wait(&sremain);
  values[count++] = v;
  sem_post(&sitems); 
}
```
草圖3正確地使用信號量強制緩衝區滿和空的條件。但是不存在互斥:兩個線程可以同時處於臨界區，這將破壞數據結構(或至少導致數據丟失)。解決方法是在臨界區段周圍包裝一個互斥鎖:
```cpp
// 簡單的單堆棧 - 請參閱上面的示例，了解如何將其轉換為多個堆棧。
// 還有一個健壯的 POSIX 實現會檢查 EINTR 和 sem_wait 的錯誤代碼。

// PTHREAD_MUTEX_INITIALIZER 用於靜態（使用 pthread_mutex_init() 用於堆棧/堆內存）

pthread_mutex_t m= PTHREAD_MUTEX_INITIALIZER; 
int count = 0;
double values[10];
sem_t sitems, sremain;

void init() {
  sem_init(&sitems, 0, 0);
  sem_init(&sremains, 0, 10); // 10個空間
}

double pop() {
  // 等到至少有一項
  sem_wait(&sitems);

  pthread_mutex_lock(&m); // 關鍵部分
  double v= values[--count];
  pthread_mutex_unlock(&m);

  sem_post(&sremain); // 嘿世界，至少有一個空間
  return v;
}

void push(double v) {
  // 等到至少有一個空間
  sem_wait(&sremain);

  pthread_mutex_lock(&m); // 關鍵部分
  values[count++] = v;
  pthread_mutex_unlock(&m);

  sem_post(&sitems); // 嘿世界，至少有一項
}
// 請注意，強大的解決方案需要檢查 sem_wait 的 EINTR 結果（稍後會詳細介紹）
```
## 有哪些常見的互斥鎖問題？
* 鎖定/解鎖錯誤的互斥鎖(由於愚蠢的輸入錯誤)
* 沒有為互斥鎖解鎖(由於在錯誤條件下提前返回)
* 資源洩漏(未調用 `pthread_mutex_destroy`)
* 使用未初始化的互斥鎖(或使用已經被銷毀的互斥鎖)
* 在線程上鎖定互斥對像兩次(不先解鎖)
* 死鎖和優先級反轉(我們稍後將討論這些)
* 假設 sem_wait、sem_trywait、sem_timedwait 成功，而不是檢查 EINTR 或 ETIMEDOUT 的返回碼