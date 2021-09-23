## 什麼是計數信號量？
計數信號包含一個值[非負]，並支持兩個操作“等待”和“post”。 Post 使信號量加1並立即返回。如果計數為零，則“wait”將等待。如果計數非零，則等待調用減少計數並立即返回。

為什麼它們的名字是“wait”和“post”?

一個類比是數餅乾罐裡的餅乾(或財寶箱裡的金幣)。在吃餅乾之前，叫“wait”。如果沒有剩餘的 cookie，那麼`wait`將不會返回:它將一直 `wait `，直到另一個線程通過調用post來增加信號量。

簡而言之，`post`增量並立即返回，而如果計數為零，則`wait`將等待。在返回它之前，將減少計數，這意味著有一個較小的 cookie。
## 如何創建信號量？
本頁介紹了未命名的信號量。不幸的是，Mac OS X 還不支持這些功能。

首先決定初始值是 0 還是其他值(例如數組中剩餘的空間數)。與 pthread 互斥鎖不同，創建信號量沒有捷徑——使用`sem_init`
```cpp
#include <semaphore.h>

sem_t s;
int main() {
  sem_init(&s, 0, 10); // 最大 cookie 為 10 // 在 OS X 上返回 -1 (=FAILED)
  sem_wait(&s); // 可以在不阻塞的情況下執行此操作 10 次
  sem_post(&s); // 宣布我們已經完成（還有一個資源項可用；增加計數）
  sem_destroy(&s); // 釋放信號量的資源
}
```
## 我可以從不同的線程調用 wait 和 post 嗎？
是的！與互斥鎖不同，增量和減量可以來自不同的線程。可以有非全局信號量嗎？它們的用途是什麼？
## 我可以使用信號量而不是互斥鎖嗎？
是的 - 儘管信號量的開銷更大。使用信號量：
用計數 1 初始化信號量。 [是最大值還是初始值？]
用 `sem_wait `替換 `...lock`
用 `sem_post `替換` ...unlock`

為什麼信號量操作的開銷應該更高？
互斥體是一個初始化的信號量，它在 `posts `之前總是 `waits`。如果相反，會陷入什麼情況？死結？比賽條件？
```cpp
sem_t s;
sem_init(&s, 0, 1);

sem_wait(&s);
// 臨界區
sem_post(&s);
```
## 我可以在信號處理程序中使用 sem_post 嗎？
## 我可以在信號處理程序中增加信號量中計數器的計數嗎？
是的! `Sem_post` 是少數幾個可以在信號處理程序中正確使用的函數之一。這意味著我們可以釋放一個正在等待的線程，它現在可以執行所有我們不允許在信號處理程序內部調用的調用(例如` printf `)。 ?????
```cpp
#include <stdio.h>
#include <pthread.h>
#include <signal.h>
#include <semaphore.h>
#include <unistd.h>

sem_t s;

void handler(int signal)
{
    sem_post(&s); /* 釋放 Kraken! */
}

void *singsong(void *param)
{
    sem_wait(&s); // 查看用於初始化它的信號量值的值
    printf("I had to wait until your signal released me!\n");
}

int main()
{
    int ok = sem_init(&s, 0, 0 /* 零初始值*/); 
    if (ok == -1) {
       perror("Could not create unnamed semaphore");
       return 1;
    }
    signal(SIGINT, handler); // 太簡單了！請參閱下面的註釋

    pthread_t tid;
    pthread_create(&tid, NULL, singsong, NULL);
    pthread_exit(NULL); /* 當沒有更多線程時，進程將退出 */
}
```
注意健壯的程序在多線程程序中不使用 `signal（）`（“信號（）在多線程進程中的影響未指定。” - 信號手冊頁）；更正確的程序將需要使用 `sigaction`。
## 我如何了解更多信息？
閱讀手冊：
* [sem_init](https://man7.org/linux/man-pages/man3/sem_init.3.html)
* [sem_wait](https://man7.org/linux/man-pages/man3/sem_wait.3.html)
* [sem_post](https://man7.org/linux/man-pages/man3/sem_post.3.html)
* [sem_destroy](https://man7.org/linux/man-pages/man3/sem_destroy.3.html)