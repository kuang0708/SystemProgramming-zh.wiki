# 更多 pthread 函數
## 如何創建 pthread？
See [Pthreads Part 1](https://github.com/kuang0708/SystemProgramming-zh/wiki/Pthreads%2C-Part-1%3A-Introduction) 其中介紹了 `pthread_create `以及`pthread_join`
## 如果我調用 pthread_create 兩次，我的進程有多少個 stacks ？

您的進程將包含三個stack ——每個線程對應一個stack 。第一個線程在進程啟動時創建，您還創建了另外兩個線程。實際上，可以有更多的stack ，但現在讓我們忽略這個複雜性。重要的思想是，每個線程都需要一個堆棧，因為堆棧包含自動變量和舊的 CPU PC 寄存器，這樣它就可以在函數完成後返回執行呼叫函數。

## 全進程和線程有什麼區別？

此外，與進程不同的是，同一進程內的線程可以共享相同的全局記憶體（數據和 heap segments）。
## `pthread_cancel` 有什麼作用？
停止線程。請注意，線程實際上可能不會立即停止。例如，它可以在線程進行操作系統調用（例如`write`）時終止。

在實踐中，很少使用`pthread_cancel`，因為它沒有給線程一個清理自己的機會(例如，它可能已經打開了一些文件)。另一種實現方法是使用布爾(int)變量，其值用於通知其他線程它們應該完成並清理。

## `exit `和 `pthread_exit `有什麼區別？

`exit(42)`退出整個流程，並設置流程退出值。這相當於在main方法中 `return 42`。進程中的所有線程都將停止。

`Pthread_exit (void *)`只停止調用線程，即線程在調用`Pthread_exit`後永遠不會返回。如果沒有其他線程在運行，pthread庫將自動完成該進程。 `Pthread_exit(…)`等價於從線程的函數中返回;兩者都完成線程並設置線程的返回值(void *指針)。

在`main`線程中調用`pthread_exit`是簡單程序確保所有線程完成的常用方法。例如，在下面的程序中，`myfunc`線程可能沒有時間啟動。

```cpp
int main() {
  pthread_t tid1, tid2;
  pthread_create(&tid1, NULL, myfunc, "Jabberwocky");
  pthread_create(&tid2, NULL, myfunc, "Vorpel");
  exit(42); //or return 42;

  // 結束後不會運行任何程式
}
```

接下來的兩個程序將等待新線程完成-

```cpp
int main() {
  pthread_t tid1, tid2;
  pthread_create(&tid1, NULL, myfunc, "Jabberwocky");
  pthread_create(&tid2, NULL, myfunc, "Vorpel");
  pthread_exit(NULL); 

  // pthread_exit 後不會運行任何程式 
  // 但是進程將繼續存在，直到兩個線程都完成
```

或者，我們在從 main 返回（或調用 exit）之前加入每個線程（即等待它完成）。

```cpp
int main() {
  pthread_t tid1, tid2;
  pthread_create(&tid1, NULL, myfunc, "Jabberwocky");
  pthread_create(&tid2, NULL, myfunc, "Vorpel");
  // 等待兩個線程皆完成 :
  void* result;
  pthread_join(tid1, &result);
  pthread_join(tid2, &result); 
  return 42;
}
```

注意 pthread_exit 版本會創建線程殭屍，但這不是一個長時間運行的進程，所以我們不在乎。

## 如何終止線程？

* 從線程函數返回
* 呼叫`pthread_exit`
* 使用`pthread_cancel`取消線程
* 終止過程(如SIGTERM);退出();返回至`main`

## pthread_join 的目的是什麼？

* 等待線程完成
* 清理線程資源
* 獲取線程的回傳值

## 如果不調用 `pthread_join `會發生什麼？

完成的線程將繼續消耗資源。最終，如果創建了足夠多的線程，`pthread_create`將失敗。實際上，這只是長時間運行的進程的問題，而對於簡單的、短命的進程則不是問題，因為當進程退出時，所有線程資源都會自動釋放。

## 我應該使用 `pthread_exit `還是 `pthread_join`？

`pthread_exit`和`pthread_join`都將讓其他線程自己完成(即使在主線程中調用)。但是，當指定的線程結束時，只有`pthread_join`將返回給您。 `Pthread_exit`不會等待，它會立即結束線程，讓您沒有機會繼續執行。

## 您可以將指向 stack 變量的指標從一個線程傳遞到另一個線程嗎？
是的。但是，您需要非常小心 stack 變量的生命週期。

```
pthread_t start_threads() {
  int start = 42;
  pthread_t tid;
  pthread_create(&tid, 0, myfunc, &start); // 錯誤!
  return tid;
}
```

上面的代碼是無效的，因為函數`start_threads`很可能會在`myfunc`啟動之前返回。這個函數傳遞了`start`的地址，但是當`myfunc`執行時，`start`不再在作用域內，它的地址將被另一個變量重用。

下面的代碼是有效的，因為堆棧變量的生存期比後台線程長。

```
void start_threads() {
  int start = 42;
  void *result;
  pthread_t tid;
  pthread_create(&tid, 0, myfunc, &start); // 對了-是有效的!
  pthread_join(tid, &result);
}
```

# 介紹競爭條件
## 如何創建具有不同起始值的十個線程
下面的代碼應該啟動十個線程，值為 0,1,2,3,...9 但是，當運行時打印出` 1 7 8 8 8 8 8 8 8 10`！你明白為什麼嗎？

```cpp
#include <pthread.h>
void* myfunc(void* ptr) {
    int i = *((int *) ptr);
    printf("%d ", i);
    return NULL;
}

int main() {
    // 每個線程獲得不同的 i 值去處理
    int i;
    pthread_t tid;
    for(i =0; i < 10; i++) {
        pthread_create(&tid, NULL, myfunc, &i); // 錯誤
    }
    pthread_exit(NULL);
}
```
上面的代碼遇到了`race condition`— i的值正在改變。新線程稍後開始(在示例輸出中，最後一個線程在循環結束後開始)。

為了克服這個競爭條件，我們將給每個線程一個指向它自己的數據區域的指針。例如，對於每個線程，我們可能想要存儲 id、起始值和輸出值:

```cpp
struct T {
  pthread_t id;
  int start;
  char result[100];
};
```
這些可以存儲在一個陣列中 -
```
struct T *info = calloc(10 , sizeof(struct T)); // reserve enough bytes for ten T structures
```
並將每個陣列元素傳遞給每個線程 -

```
pthread_create(&info[i].id, NULL, func, &info[i]);
```

## 為什麼有些功能，例如asctime、getenv、strtok、strerror 不是線程安全的？
為了回答這個問題，讓我們看一個也不是“線程安全”的簡單函數

```cpp
char *to_message(int num) {
    char static result [256];
    if (num < 10) sprintf(result, "%d : blah blah" , num);
    else strcpy(result, "Unknown");
    return result;
}
```
在上面的代碼中，結果 buffer 存儲在全局記憶體中。這很好——我們不想回傳一個指向 stack 上無效地址的指標，但是整個內存中只有一個結果緩衝區。如果兩個線程同時使用它，那麼其中一個會破壞另一個:
<br>
<table> 
<tr> 
<th>時間</th>
<th>線程1</th>
<th>線程2</th>
<th>註釋</th>
</tr> 
<tr>
<td>1</td>
<td>to_m(5)</td>
<td></td>
<td></td>
</tr>
<tr>
<td>2</td>
<td></td>
<td>to_m(99)</td>
<td>現在兩個線程都將看到存儲在結果 buffer 中的“未知”</td>
</tr>
<br>

## 什麼是條件變量、信號量、互斥量？

這些是用於防止競爭條件並確保在同一程序中運行的線程之間正確同步的同步鎖。此外，這些鎖在概念上與kernel 內部使用的原語相同。

## 使用線程比 forking 進程有什麼優勢嗎？

是的！線程之間共享信息很容易，因為（同一進程的）線程位於同一個虛擬內存空間中。此外，創建線程比創建（forking）進程要快得多

## 使用線程而不是 forking 進程有什麼缺點嗎？

是的！完全沒關西！由於線程位於同一進程中，因此一個線程可以訪問與其他線程相同的虛擬內存。單個線程可以終止整個進程（例如，通過嘗試讀取地址零）。

## 你可以 fork 一個多線程的進程嗎？

可以的！然而子進程只有一個線程（它是調用 fork 的線程的克隆。我們可以將其視為一個簡單的例子，其中後台線程永遠不會在子進程中打印出第二條訊息。

```cpp
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

static pid_t child = -2;

void *sleepnprint(void *arg) {
  printf("%d:%s starting up...\n", getpid(), (char *) arg);

  while (child == -2) {sleep(1);} /* 稍後我們將使用條件變量 */

  printf("%d:%s finishing...\n",getpid(), (char*)arg);

  return NULL;  
}
int main() {
  pthread_t tid1, tid2;
  pthread_create(&tid1,NULL, sleepnprint, "New Thread One");
  pthread_create(&tid2,NULL, sleepnprint, "New Thread Two");
  
  child = fork();
  printf("%d:%s\n",getpid(), "fork()ing complete");
  sleep(3);
    
  printf("%d:%s\n",getpid(), "Main thread finished");
  
  pthread_exit(NULL);
  return 0; /* 永遠不會執行 */
}
```

```
8970:New Thread One starting up...
8970:fork()ing complete
8973:fork()ing complete
8970:New Thread Two starting up...
8970:New Thread Two finishing...
8970:New Thread One finishing...
8970:Main thread finished
8973:Main thread finished
```

在實踐中，在 forking 之前創建線程可能會導致意外錯誤，因為(如上所示)在 forking 時其他線程會立即終止。另一個線程可能只是鎖定了一個互斥對象(例如呼叫 malloc )，並且再也不會解鎖它。高級用戶可能會發現`pthread_atfork`很有用，但是我們建議您通常盡量避免在 forking 之前創建線程，除非您完全理解這種方法的局限性和困難。

## 是否有其他原因 `fork `可能比創建線程更可取。

創建單獨的進程很有用

* 當需要更多的安全性時(例如，Chrome 瀏覽器對不同的標籤使用不同的進程)
* 當運行一個現有的和完整的程序時，需要一個新的進程(例如啟動'gcc')
* 當你運行同步原語時，每個進程都在系統中操作某些東西

## 如何了解更多信息？

請參閱[手冊](https://man7.org/linux/man-pages/man3/pthread_create.3.html)中的完整示例以及[ pthread 參考指南](https://man7.org/linux/man-pages/man7/pthreads.7.html) ALSO：[簡明第三方示例代碼解釋創建、加入和退出](https://www.thegeekstuff.com/2012/04/terminate-c-thread/)