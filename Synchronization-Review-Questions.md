# 主題
* 原子操作 
* 臨界區 
* 生產者消費者問題 
* 使用條件變量 
* 使用計數信號量 
* 實施障礙 
* 實現 ring buffer
* 使用 pthread_mutex 
* 實現生產者消費者 
* 分析多線程編碼

# 問題
* 什麼是原子操作？ 
* 為什麼以下不能在並行代碼中工作
```cpp
//在全域部分
size_t a;
//在 pthread 函數中
for(int i = 0; i < 100000000; i++) a++;
```
而這會？
```cpp
//在全域部分
atomic_size_t a;
//在 pthread 函數中
for(int i = 0; i < 100000000; i++) atomic_fetch_add(a, 1);
```

* 原子操作有什麼缺點?什麼會更快:保持一個局部變量還是許多原子操作?
* 什麼是關鍵部分?
* 一旦您確定了一個臨界區，有什麼方法可以確保同一時刻只有一個線程在該區域?
* 在這裡確定關鍵部分
```cpp
struct linked_list;
struct node;
void add_linked_list(linked_list *ll, void* elem){
    node* packaged = new_node(elem);
    if(ll->head){
         ll->head = 
    }else{
         packaged->next = ll->head;
         ll->head = packaged;
         ll->size++;
    }
    
}

void* pop_elem(linked_list *ll, size_t index){
    if(index >= ll->size) return NULL;
    
    node *i, *prev;
    for(i = ll->head; i && index; i = i->next, index--){
        prev = i;
    }

    //i 指向我們需要彈出的元素，prev before
    if(prev->next) prev->next = prev->next->next;
    ll->size--;
    void* elem = i->elem;
    destroy_node(i);
    return elem;
}
```
你能把關鍵部分弄得多緊?

* 什麼是生產者消費者問題?上面的生產者消費者問題如何在上面的部分中使用?生產者消費者問題與讀者作者問題有何關聯?
* 什麼是條件變量?為什麼使用一個 `while `迴圈有優勢?
* 為什麼這個代碼是危險的?
```cpp
if(not_ready){
     pthread_cond_wait(&cv, &mtx);
}
```
* 什麼是計數信號量?給我一個類比餅乾罐/披薩盒/限量食品。

* 什麼是線程障礙?

* 使用計數信號量來實現 barrier。

* 寫一個生產者/消費者隊列，那么生產者消費者堆棧呢?

* 給我一個帶有條件變量的讀寫鎖的實現，用你需要的任何東西創建一個結構體，它只需要能夠支持以下函數
```cpp
void reader_lock(rw_lock_t* lck);
void writer_lock(rw_lock_t* lck);
void reader_unlock(rw_lock_t* lck);
void writer_unlock(rw_lock_t* lck);
```
唯一的規範是在`reader_lock`和`reader_unlock`之間，沒有寫入器可以寫入。在寫入器鎖之間，一次只能有一個寫入器在寫入。

* 編寫代碼，只使用三個計數信號量來實現生產者消費者。假設可能有多個線程呼叫 enqueue 和 dequeue 。確定每個信號量的初始值。
* 編寫代碼，使用條件變量和互斥對象來實現生產者消費者。假設可能有多個線程呼叫 enqueue和 dequeue。
* 使用 CVs 實現不允許全局值大於 100 的 add (unsigned int)和 subtract (unsigned int)阻塞函數。
* 使用 CVs 為 15 個線程實現一個屏障。
* 下列說法有多少是正確的？
     * 可以有多個活躍的 readers
     * 可以有多個活躍的 writers
     * 當有一個活動的 writers 時，活動的 readers 數量必須為零
     * 如果有一個活躍的 readers，活躍的 writers 數量必須為零
     * writers 必須等待當前活動的 readers 完成操作
* 待辦事項:分析多讀代碼段