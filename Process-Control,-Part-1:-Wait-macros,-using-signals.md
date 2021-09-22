# 等待 Macros
## 我可以找出我孩子的退出值嗎？
您可以找到子退出值的最低 8 位（`main() `的回傳值或`exit()` 中包含的值）：使用“Wait macros” - 通常您將使用 "WIFEXITED" 和 "WEXITSTATUS" 。有關更多信息，請參見 `wait`/`waitpid `手冊）。
```cpp
int status;
pid_t child = fork();
if (child == -1) return 1; // 失敗
if (child > 0) { /* 我是父母 - 等待孩子完成 */
    pid_t pid = waitpid(child, &status, 0);
    if (pid != -1 && WIFEXITED(status)) {
        int low8bits = WEXITSTATUS(status);
        printf("Process %d returned %d" , pid, low8bits);
    }
} else { /* 我是孩子 */
    // 做點有趣的
    execl("/bin/ls", "/bin/ls", ".", (char *) NULL); // "ls ."
}
```
一個進程只能有 256 個回傳值，其餘的位是信息性的。
## 位元移位
請注意，無需記住這一點，這只是對信息如何存儲在狀態變量中的高級概述
來自Android源代碼：
```cpp
/* 如果是 WIFEXITED(STATUS)，是狀態的低 8 位 */

#define __WEXITSTATUS(status) (((status) & 0xff00) >> 8)

/* 如果是 WIFSIGNALED(STATUS)，是終止信號 */

#define __WTERMSIG(status) ((status) & 0x7f)

/* 如果是 WIFSTOPPED(STATUS), 是阻止孩子的信號。 */

#define __WSTOPSIG(status) __WEXITSTATUS(status)

/* 如果 STATUS 指示正常終止，則非零 */
```
#define __WIFEXITED(status) (__WTERMSIG(status) == 0)
kernel 有一種內部方式來跟踪信號、退出或停止。該 API 是抽象的，以便內核開發人員可以隨意更改。
## 小心點
記住，只有在前提條件滿足時，這些 macros 才有意義。這意味著如果進程被通知，則不會定義進程的退出狀態。 macros 不會為您執行檢查，因此要由編程來確保邏輯被檢出。
# 信號
## 甚麼是信號?
信號是 kernel 提供給我們的一種構造。它允許一個進程異步地向另一個進程發送信號(比如消息)。如果這個過程想要接收信號，它可以，然後，對於大多數信號，它可以決定如何處理這個信號。這裡有一個簡短的(不全面的)信號列表。

  Name   | Default Action                       |  通常的用例                       
--------|-------------------------------------|---------------------------------
 SIGINT  | Terminate Process (Can be caught)    | Tell the process to stop nicely  
 SIGQUIT | Terminate Process (Can be caught)    | Tells the process to stop harshly
 SIGSTOP | Stop Process (Cannot be caught)      | Stops the process to be continued
 SIGCONT | Continues a Process                  | Continues to run the process     
 SIGKILL | Terminate Process (Cannot be caught) | You want your process gone    

## 什麼時候產生信號？
* 當用戶發送一個信號。例如，您在終端，發送`CTRL-C`
* 當系統事件發生時。例如，當您的一個孩子退出時，您會在分叉後得到一個`SIGCHILD`。
* 當另一個程序發送它時。例如，當你執行`kill -9 PID`時，它會發送`SIGKILL`
* 當觸發適當的硬件中斷時。例如，如果你訪問了一個你不應該訪問的頁面，硬件會生成一個被內核攔截的段錯誤中斷。內核找到引起這個問題的進程，並發送一個軟件中斷信號`SIGSEGV`。
## 我可以暫停我的孩子嗎？
是的!您可以通過發送 SIGSTOP 信號來臨時暫停正在運行的進程。如果成功，它將凍結一個進程;即該進程將不會被分配更多的 CPU 時間。

要允許進程繼續執行，請向它發送 SIGCONT 信號。

例如，這個程序每秒緩慢打印一個點，最多可打印 59 個點。
```cpp
#include <unistd.h>
#include <stdio.h>
int main() {
    printf("My pid is %d\n", getpid());
    int i = 60;
    while (--i) { 
        write(1, ".", 1);
        sleep(1);
    }
    write(1, "Done!", 5);
    return 0;
}
```
我們將首先在後台啟動該過程（注意末尾的 &）。然後使用 kill 命令從 shell 進程向它發送一個信號。
```
>./program &
My pid is 403
...
>kill -SIGSTOP 403
>kill -SIGCONT 403
```
## 我該如何用 C 殺死/停止/暫停我的孩子？
在 C 中，使用 kill POSIX 調用向孩子發送信號，
```cpp
kill(child, SIGUSR1); // 發送用戶定義的信號
kill(child, SIGSTOP); // 停止子進程（子進程無法阻止）
kill(child, SIGTERM); // 終止子進程（子進程可以阻止這個）
kill(child, SIGINT); //相當於 CTRL-C（默認關閉進程）
```
正如我們在上面看到的，shell 中還有一個 kill 命令可用，例如獲取正在運行的進程列表，然後終止進程 45 和進程 46
```
ps
kill -l 
kill -9 45
kill -s TERM 46
```
## 如何檢測 “CTRL-C” 並優雅地清理？
我們稍後將回到信號 - 這只是一個簡短的介紹。在 Linux 系統上，如果您有興趣了解更多信息（例如異步信號安全的系統和庫調用列表），請參閱 `man -s7 signal`。

信號處理程序內部的可執行代碼有嚴格的限制。大多數庫和系統調用不是“異步信號安全”的——它們可能不會在信號處理程序中使用，因為它們不是可重入的安全。在單線程程序中，信號處理暫時中斷程序執行，以執行信號處理程序代碼。假設您的原始程序在執行`malloc`的庫代碼時被中斷;malloc使用的內存結構將不會處於一致狀態。呼叫`printf`(它使用`malloc`)作為信號處理程序的一部分是不安全的，並將導致“未定義的行為”，即它不再是一個有用的、可預測的程序。在實踐中，您的程序可能會崩潰、計算或生成不正確的結果或停止運行(“死鎖”)，這完全取決於您的程序在執行信號處理程序代碼時正在執行的內容。
信號處理程序的一個常見用途是設置一個布林旗幟，作為程序正常運行的一部分，偶爾輪詢（讀取）該標誌。例如，
```cpp
int pleaseStop; // 查看“volatile sig_atomic_t”為什麼更好的註釋

void handle_sigint(int signal) {
    pleaseStop = 1;
}

int main() {
    signal(SIGINT, handle_sigint);
    pleaseStop = 0;
    while (! pleaseStop) { 
        /* 應用邏輯在這裡 */ 
    }
    /* 清理代碼在這裡 */
}
```
上面的代碼在紙上看起來可能是正確的。然而，我們需要向編譯器和將執行`main()`循環的 CPU 內核提供一個提示。我們需要防止編譯器優化:表達式`! pleaseStop`似乎是一個循環不變量，即永遠為真，所以可以簡化為`true`。其次，我們需要確保`pleaseStop`的值不是使用 CPU 寄存器緩存的，而是總是從主存讀取和寫入。 `sig_atomic_t`類型意味著變量的所有位都可以作為“原子操作”讀取或修改——單個不可中斷操作。不可能讀取由一些新位值和舊位值組成的值。

通過使用正確的類型 `volatilesig_atomic_t`指定`pleaseStop`，我們可以編寫可移植代碼，在信號處理程序返回後退出主循環。在大多數現代平台上，`sig_atomic_t`類型可以像`int`一樣大，但在嵌入式系統上可以像`char`一樣小，並且只能表示(-127到127)值。
```cpp
volatile sig_atomic_t pleaseStop;
```
這種模式的兩個例子可以在基於終端的 1Hz 4bit 計算機“COMP”中找到
([https://github.com/gto76/comp-cpp/blob/1bf9a77eaf8f57f7358a316e5bbada97f2dc8987/src/output.c#L121](https://github.com/gto76/comp-cpp/blob/1bf9a77eaf8f57f7358a316e5bbada97f2dc8987/src/output.c#L121))
使用了兩個布林旗幟。一個用於標記 `SIGINT `(CTRL-C)的交付，並優雅地關閉程序，另一個用於標記`SIGWINCH`信號，以檢測終端的大小調整併重新繪製整個顯示器。

