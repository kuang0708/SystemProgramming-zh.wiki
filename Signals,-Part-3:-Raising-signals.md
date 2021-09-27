## 如何從 shell 向進程發送信號？
您已經知道一種發送 `SIG_INT`的方法，只需在 shell 中輸入 `CTRL-C` 您可以使用 `kill`（如果您知道進程 ID）和 `killall`（如果您知道進程名稱）

```cpp
# 首先讓我們使用 ps 和 grep 來查找我們要向其發送信號的進程
$ ps au | grep myprogram
angrave  4409   0.0  0.0  2434892    512 s004  R+    2:42PM   0:00.00 myprogram 1 2 3

#發送 SIGINT 信號到進程 4409（相當於 `CTRL-C`）
$ kill -SIGINT 4409

#發送 SIGKILL（終止進程）
$ kill -SIGKILL 4409
$ kill -9 4409
```
`killall`類似，只是它按程序名稱匹配。接下來的兩個範例，發送 `SIGINT`然後發送 `SIGKILL`以終止正在運行 `myprogram`的進程

```
# 發送 SIGINT（SIGINT 可以忽略）
$ killall -SIGINT myprogram

# SIGKILL (-9) 不容忽視！
$ killall -9 myprogram
```

## 如何從正在運行的 C 程序向進程發送信號？
使用`raise`或`kill`

```cpp
int raise(int sig); // 給自己一個信號！
int kill(pid_t pid, int sig); // 向另一個進程發送信號
```

對於非 root 進程，信號只能發送到同一用戶的進程，即你不能只是 SIGKILL 我的進程！有關更多詳細信息，請參閱 kill(2) 即 man -s2。

## 如何向特定線程發送信號？
使用 `pthread_kill`

```cpp
int pthread_kill(pthread_t thread, int sig)
```
在下面的例子中，新創建的線程執行 `func`會被 `SIGINT`中斷

```cpp
pthread_create(&tid, NULL, func, args);
pthread_kill(tid, SIGINT);
pthread_kill(pthread_self(), SIGKILL); // 發送 SIGKILL 給我自己
```

## `pthread_kill(threadid, SIGKILL)` 會殺死進程或線程嗎？
單個線程可以設置信號掩碼，但信號配置（為每個信號執行的處理程序/表）是每天流程而不是動作每個線程的。呼叫 `sigaction`，因為您正在進程中的所有線程設置一個信號處理程序。

## 如何捕捉（處理）信號？

您可以選擇異步或同步掛起信號的句柄。

安裝一個信號處理程序，使用`sigaction`(或者，對於簡單的例子，`signal`)異步處理信號。

要同步捕獲掛起的信號，可以使用`sigwait`(它會阻塞直到信號被傳遞)或`signalfd`(它也會阻塞並提供一個文件描述符，可以通過`read()`來檢索掛起的信號)。

有關使用`sigwait`的示例，請參閱`Signals, Part 4`