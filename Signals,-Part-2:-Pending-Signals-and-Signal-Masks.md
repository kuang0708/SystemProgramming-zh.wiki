# 深度信號
## 如何了解有關信號的更多信息？
linux 手冊在第 2 節中討論了信號系統調用。在第 7 節中還有一篇更長的文章（雖然不在 OSX/BSD 中）：

```
man -s7 signal
```
## 信號術語
* 已生成 - 信號正在內核中由殺死系統調用創建。
* 待定 - 尚未交付，但即將交付
* 阻塞 - 未傳遞，因為沒有信號處置允許傳遞信號
* 已交付 - 已交付給流程，正在採取所描述的行動
* 抓住 - 當進程停止一個信號銷毀它並用它做其他事情時

## 什麼是進程的信號處理？
對於每個進程，每個信號都有一個配置，這意味著當信號傳遞給進程時將會發生什麼動作。例如，默認的處置  SIGINT 是終止它。信號配置可以通過調用 signal() (這很簡單，但不可移植，因為在不同的 POSIX 架構上它的實現有細微的差異，也不推薦在多線程程序中使用)或`sigaction`(稍後討論)來改變。可以將進程對所有可能信號的處理想像成一個函數指針條目表(每個函數指針對應一個可能的信號)。

信號的默認配置可以是忽略信號、停止進程、繼續已停止的進程、終止進程或終止進程並轉儲一個“core”文件。注意，核心文件是進程內存狀態的表示，可以使用調試器檢查它。

## 多個信號可以排隊嗎？

不能-但是有可能有信號處於掛起狀態。如果一個信號是掛起的，這意味著它還沒有被交付給進程。一個信號掛起的最常見原因是進程(或線程)當前阻塞了那個特定的信號。

如果一個特定的信號(如 SIGINT)處於等待狀態，則不可能再次將相同的信號排隊。

可能有多個不同類型的信號處於掛起狀態。例如，SIGINT 和 SIGTERM 信號可能正在等待(即尚未交付到目標進程)。

## 如何屏蔽信號？
可以通過設置進程信號掩碼或在編寫多線程程序時設置線程信號掩碼來阻止信號（意味著它們將保持掛起狀態）。

# 線程/子項中的處置

## 創建新線程時會發生什麼？
新線程繼承調用線程掩碼的副本

```cpp
pthread_sigmask( ... ); // 設置我的掩碼以阻止某些信號的傳遞
pthread_create( ... ); // 新線程將從相同掩碼的副本開始
```

## forking 時會發生什麼？
子進程繼承父進程的信號配置的副本。換句話說，如果在創建 forking 之前已經安裝了 SIGINT 處理程序，那麼如果 SIGINT 被傳遞給子進程，子進程也將調用該處理程序。

注意，子進程的掛起信號在 fork 過程中不會被繼承。

## 執行期間會發生什麼？
信號掩模和信號配置都傳遞到執行程序中。 [https://www.gnu.org/software/libc/manual/html_node/Executing-a-File.html#Executing-a-File](https://www.gnu.org/software/libc/manual/html_node/Executing-a-File.html#Executing-a-File)等待信號也被保留。信號處理程序被重置，因為原來的處理程序代碼隨著舊進程一起消失了。

## 如何在單線程程序中阻塞信號？
使用 `sigprocmask`!使用 sigprocmask，您可以設置新的掩碼，將要阻塞的新信號添加到進程掩碼中，並解除當前阻塞的信號的阻塞。您還可以通過為 oldset 傳入一個非空值來確定現有掩碼(並在以後使用它)。

```
int sigprocmask(int how, const sigset_t *set, sigset_t *oldset);`
```
從 sigprocmask 的 Linux 手冊，

```
SIG_BLOCK: 阻塞信號的集合是當前集合和集合參數的並集。
SIG_UNBLOCK: 集合中的信號從當前的阻塞信號集合中移除。允許嘗試解除阻塞未阻塞的信號。
SIG_SETMASK: 阻塞信號集設置為參數集。

```
Sigset 類型的行為類似於位圖，除了使用函數而不是使用 & 和 | 顯式設置和取消設置位。

在修改一個比特之前忘記初始化信號集是一個常見的錯誤。例如,

```cpp
sigset_t set, oldset;
sigaddset(&set, SIGINT); // Ooops!
sigprocmask(SIG_SETMASK, &set, &oldset)
```

正確的代碼將集合初始化為全開或全關。例如，

```cpp
sigfillset(&set); // 所有信號
sigprocmask(SIG_SETMASK, &set, NULL); // 屏蔽所有信號！
// (實際上 SIGKILL 或 SIGSTOP 不能被阻止...)

sigemptyset(&set); // 沒有信號
sigprocmask(SIG_SETMASK, &set, NULL); // 再次將掩碼設置為空
```

## 如何在多線程程序中阻塞信號？
阻塞信號在多線程程序和單線程程序中類似:

* 使用 pthread_sigmask 而不是 sigprocmask
* 在所有線程中阻塞一個信號以防止它的異步傳遞

確保信號在所有線程中被阻塞的最簡單方法是在創建新線程之前在主線程中設置信號掩碼

```cpp
sigemptyset(&set);
sigaddset(&set, SIGQUIT);
sigaddset(&set, SIGINT);
pthread_sigmask(SIG_BLOCK, &set, NULL);

// 這個線程和新線程會阻塞 SIGQUIT 和 SIGINT
pthread_create(&thread_id, NULL, myfunc, funcparam);
```

正如我們在 sigprocmask 中看到的那樣，pthread_sigmask 包含一個“how”參數，用於定義如何使用信號集：

```cpp
pthread_sigmask(SIG_SETMASK, &set, NULL); // 用給定的信號集替換線程的掩碼
pthread_sigmask(SIG_BLOCK, &set, NULL);   // 將信號集添加到線程的掩碼中
pthread_sigmask(SIG_UNBLOCK, &set, NULL); // 從線程的掩碼中刪除信號集
```

## 多線程程序中的掛起信號是如何傳遞的？
一個信號被傳遞到任何不阻塞該信號的信號線程。 
如果兩個或多個線程都可以接收到信號，那麼哪個線程會被中斷是任意的！