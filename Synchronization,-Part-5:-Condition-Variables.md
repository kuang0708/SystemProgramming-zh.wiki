# 條件變量介紹
## 熱身
命名這些屬性！
* 一次只能有一個進程(/線程)在 CS 中。
* 如果等待，則另一個進程只能進入 CS 有限的次數
* "如果 CS 中沒有其他進程那麼進程可以立即進入 CS"
看[第四章](https://github.com/kuang0708/SystemProgramming-zh/wiki/Synchronization%2C-Part-4%3A-The-Critical-Section-Problem)可以找到答案

## 什麼是條件變量？你如何使用它們？什麼是虛假喚醒？
條件變量允許一組線程休眠直到被激活!你可以胳肢一條或所有正在睡覺的線程。如果您只喚醒一個線程，那麼操作系統將決定喚醒哪個線程。你不會直接喚醒線程，而是“通知”條件變量，然後喚醒條件變量中正在休眠的一個(或所有)線程。

條件變量與互斥鎖和循環一起使用(用於檢查條件)。

偶爾一個等待的線程可能會毫無理由地喚醒(這被稱為虛假喚醒)!這不是問題，因為您總是在循環中使用`wait`來測試必須為真才能繼續的條件。

在條件變量中休眠的線程通過調用`pthread_cond_broadcast`(喚醒全部線程)或`pthread_cond_signal`(喚醒一個線程)來喚醒。注意，儘管有函數名，但這與 POSIX `signals`沒有任何關係!

## `pthread_cond_wait `有什麼作用？
呼叫 `pthread_cond_wait `執行三個步驟：
1. 解鎖互斥鎖 
2. 等待（休眠直到 `pthread_cond_signal `在同一條件變量上被調用）。它以原子方式執行 1 和 2。 
3. 返回前，鎖定互斥鎖
## （進階主題）為什麼條件變量也需要互斥鎖？
條件變量需要互斥鎖有三個原因。最簡單的理解是，它可以防止早期喚醒消息(`signal`或 `broadcast`功能)“丟失”。想像一下，在調用`pthread_cond_wait`之前滿足條件的事件序列(時間沿著頁面向下運行)。在這個例子中，喚醒信號丟失了!

線程 1                 | 線程 2
-------------------------|---------
`while (answer < 42) {`  | &nbsp;
&nbsp;                   | `answer++`
&nbsp;                   | `p_cond_signal(cv)`
`p_cond_wait(cv, m) `    | &nbsp;

如果兩個線程都鎖定了一個互斥鎖，信號不能發送，直到調用`pthread_cond_wait(cv, m)`(然後在內部解鎖互斥鎖)

第二個常見原因是更新程序狀態(`answer`變量)通常需要互斥—例如，多個線程可能正在更新answer的值。

第三個微妙的原因是為了滿足我們在此僅概述的實時調度問題:在時間關鍵型應用程序中，應該允許具有最高優先級的等待線程首先繼續。為了滿足這個要求，互斥鎖也必須在調用`pthread_cond_signal`或`pthread_cond_broadcast`之前被鎖定。對於好奇的人來說，[這裡](https://groups.google.com/forum/?hl=ky&pli=1#!msg/comp.programming.threads/wEUgPq541v8/ZByyyS8acqMJ)有一個更長的歷史討論。
## 為什麼會存在虛假喚醒？
性能。在多 cpu 系統上，競爭條件可能會導致喚醒(信號)請求不被注意。內核可能不會檢測到這個丟失的喚醒調用，但可以檢測到它可能發生的時間。為了避免可能丟失的信號，線程被喚醒，以便程序代碼可以再次測試條件。
## 範例
條件變量總是與互斥鎖一起使用。 在呼叫 wait 之前，必須鎖定互斥鎖，並且 wait 必須用迴圈包裝。

```cpp
pthread_cond_t cv;
pthread_mutex_t m;
int count;

// 初始
pthread_cond_init(&cv, NULL);
pthread_mutex_init(&m, NULL);
count = 0;

pthread_mutex_lock(&m);
while (count < 10) {
    pthread_cond_wait(&cv, &m); 
    /* 請記住 cond_wait 在阻塞（等待）之前解鎖互斥鎖！ */
    /* 解鎖後，其他線程可以聲明互斥鎖。*/
    /* 當這個線程稍後被喚醒時，它會  */
    /* 返回前重新鎖定互斥鎖 */
}
pthread_mutex_unlock(&m);

//稍後用 pthread_cond_destroy(&cv) 清理；和 mutex_destroy

// 在另一個線程增量計數中：
while (1) {
    pthread_mutex_lock(&m);
    count++;
    pthread_cond_signal(&cv);
    /* 即使另一個線程被喚醒，它也不能不返回 */
    /* 從 pthread_cond_wait 直到我們解鎖了互斥鎖。 這是 */
    /* 好東西！實際上，通常最好的做法是調用*/
    /* 解鎖互斥鎖之前的 cond_signal 或 cond_broadcast */
    pthread_mutex_unlock(&m);
}
```

# 實現計數信號量
* 我們可以使用條件變量實現計數信號量。 
* 每個信號量都需要一個計數、一個條件變量和一個互斥鎖
```cpp
typedef struct sem_t {
    int count; 
    pthread_mutex_t m;
    pthread_condition_t cv;
} sem_t;
```
實現 `sem_init `初始化互斥量和條件變量

```cpp
int sem_init(sem_t *s, int pshared, int value) {
    if (pshared) { errno = ENOSYS /* '未實施'*/; return -1; }

    s->count = value;
    pthread_mutex_init(&s->m, NULL);
    pthread_cond_init(&s->cv, NULL);
    return 0;
}
```
我們的 `sem_post `實現需要增加計數。我們還將喚醒在條件變量中休眠的任何線程。請注意，我們鎖定和解鎖互斥鎖，因此一次只能有一個線程位於臨界區中。
```cpp
sem_post(sem_t *s) {
    pthread_mutex_lock(&s->m);
    s->count++;
    pthread_cond_signal(&s->cv); /* 見說明 */ 
    /* 一個被喚醒的線程必須獲得鎖，所以它也必須等到我們調用 unlock */

    pthread_mutex_unlock(&s->m);
}
```
如果信號量的計數為0，則`sem_wait`的實現可能需要休眠。就像`sem_post`一樣，我們使用鎖包裝臨界區(這樣一次只能有一個線程執行我們的代碼)。注意，如果線程確實需要等待，那麼互斥鎖將被解鎖，允許另一個線程進入`sem_post`並將我們從睡眠中喚醒!

注意，即使線程被喚醒，在它從`pthread_cond_wait`返回之前，它必須重新獲取鎖，所以它將不得不等待一段時間(例如，直到sem_post完成)。

```cpp
sem_wait(sem_t *s) {
    pthread_mutex_lock(&s->m);
    while (s->count == 0) {
        pthread_cond_wait(&s->cv, &s->m); /*解鎖互斥鎖，等待，重新鎖定互斥鎖 */
    }
    s->count--;
    pthread_mutex_unlock(&s->m);
}
```
`sem_post`一直調用`pthread_cond_signal`不會中斷 sem_wait 嗎?回答:不!只有計數非零時，我們才能通過循環。實際上，這意味著即使沒有等待的線程，`sem_post`也會調用不必要的`pthread_cond_signal`。更有效的實現只在必要時調用`pthread_cond_signal`，例如。
```cpp
    /* 我們是否從 0 增加到 1 次以向在 sem_post 中休眠的線程發出信號 */
    if (s->count == 1) /* 喚醒一個等待線程！ */
        pthread_cond_signal(&s->cv);
```
## 其他信號量注意事項

* 真正的信號量實現包括一個隊列和調度問題，以確保公平性和優先級，例如喚醒最高優先級最長的睡眠線程。
* 此外，`sem_init`的高級用法允許進程間共享信號量。我們的實現只適用於同一進程中的線程。