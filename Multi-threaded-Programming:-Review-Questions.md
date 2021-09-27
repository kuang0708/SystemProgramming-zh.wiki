>警告 - 問題編號可能會發生變化

## Q1
以下代碼是線程安全的嗎？將以下代碼重新設計為線程安全的。提示：如果每個調用的消息內存都是唯一的，則不需要互斥鎖。

```cpp
static char message[20];
pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;

void *format(int v) {
  pthread_mutex_lock(&mutex);
  sprintf(message, ":%d:" ,v);
  pthread_mutex_unlock(&mutex);
  return message;
}
```

## Q2

下列哪個選項不會導致進程退出?

* 在最後一個正在運行的線程中從pthread的啟動函數返回。
* 從main返回的原始線程。
* 任何導致分割錯誤的線程。
* 任何調用`exit`的線程。
* 在主線程中調用`pthread_exit`，而其他線程仍在運行。

## Q3

為以下程序將打印的“W”字符的數量寫一個數學表達式。假設 a,b,c,d 是小的正整數。您的答案可能會使用返回其最低值參數的“min”函數。

```cpp
unsigned int a=...,b=...,c=...,d=...;

void* func(void* ptr) {
  char m = * (char*)ptr;
  if(m == 'P') sem_post(s);
  if(m == 'W') sem_wait(s);
  putchar(m);
  return NULL;
}

int main(int argv, char** argc) {
  sem_init(s,0, a);
  while(b--) pthread_create(&tid, NULL, func, "W"); 
  while(c--) pthread_create(&tid, NULL, func, "P"); 
  while(d--) pthread_create(&tid, NULL, func, "W"); 
  pthread_exit(NULL); 
  /*當所有線程都退出時，進程將完成 */
}
```

## Q4
完成以下代碼。下面的代碼應該交替輸出`A`和`B`。它表示兩個輪流執行的線程。在`func`中添加條件變量調用，這樣等待的線程就不需要不斷地檢查`turn`變量。 Q: pthread_cond_broadcast 是必要的還是pthread_cond_signal 足夠?

```cpp
pthread_cond_t cv = PTHREAD_COND_INITIALIZER;
pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;

void* turn;

void* func(void* mesg) {
  while(1) {
// 添加互斥鎖和條件變量調用...

    while(turn == mesg) { 
        /* 再次輪詢...改變我 - 這個繁忙的循環會消耗 CPU 時間！ */ 
    }

    /* 在這個線程上做事*/
    puts( (char*) mesg);
    turn = mesg;
    
  }
  return 0;
}

int main(int argc, char** argv){
  pthread_t tid1;
  pthread_create(&tid1, NULL, func, "A");
  func("B"); // 無需創建另一個線程 - 只需使用主線程
  return 0;
}
```

## Q5
識別給定代碼中的關鍵部分。添加互斥鎖使代碼線程安全。添加條件變量調用，使`total`永遠不會變為負數或大於1000。相反，調用應該阻塞，直到安全了才能繼續。解釋為什麼需要`pthread_cond_broadcast`。

```cpp
int total;
void add(int value) {
 if(value < 1) return;
 total += value;
}
void sub(int value) {
 if(value < 1) return;
 total -= value;
}
```

## Q6
非線程安全的數據結構有`size()` `enq`和`deq`方法。使用條件變量和互斥鎖來完成線程安全的阻塞版本。

```cpp
void enqueue(void* data) {
  // 如果 size() 變得大於 256 應該阻塞
  enq(data);
}
void* dequeue() {
  // 如果 size() 為 0 應該阻塞
  return deq();
}
```

## Q7

您的初創公司使用最新的交通信息提供路徑規劃。你的實習生創建了一個非線程安全的數據結構，它有兩個函數:`shortest`(使用但不修改圖)和`set_edge`(修改圖)。

```cpp
graph_t* create_graph(char* filename); // 呼叫一次

// 回傳一個新的堆對象，它是從頂點 i 到 j 的最短路徑
path_t* shortest(graph_t* graph, int i, int j); 

// 更新從頂點 i 到 j 的邊
void set_edge(graph_t* graph, int i, int j, double time); 
  
```
為了提高性能，多個線程必須能夠同時調用 `shortest`，但當在`shortest`或`set_edge`中沒有其他線程在執行時，只能由一個線程修改圖。

使用互斥鎖和條件變量來實現讀寫解決方案。下面顯示了一個不完整的嘗試。雖然這個嘗試是線程安全的(因此在演示日足夠了!)，但它不允許多個線程同時計算`shortest`路徑，並且沒有足夠的吞吐量。

```cpp
path_t* shortest_safe(graph_t* graph, int i, int j) {
  pthread_mutex_lock(&m);
  path_t* path = shortest(graph, i, j);
  pthread_mutex_unlock(&m);
  return path;
}
void set_edge_safe(graph_t* graph, int i, int j, double dist) {
  pthread_mutex_lock(&m);
  set_edge(graph, i, j, dist);
  pthread_mutex_unlock(&m);
}
```