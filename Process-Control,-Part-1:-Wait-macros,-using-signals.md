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

#define __WIFEXITED(status) (__WTERMSIG(status) == 0)
kernel 有一種內部方式來跟踪信號、退出或停止。該 API 是抽象的，以便內核開發人員可以隨意更改。
## 小心點
記住，只有在前提條件滿足時，這些 macros 才有意義。這意味著如果進程被通知，則不會定義進程的退出狀態。 macros 不會為您執行檢查，因此要由編程來確保邏輯被檢出。
# 信號
## 甚麼是信號?
信號是 kernel 提供給我們的一種構造。它允許一個進程異步地向另一個進程發送信號(比如消息)。如果這個過程想要接收信號，它可以，然後，對於大多數信號，它可以決定如何處理這個信號。這裡有一個簡短的(不全面的)信號列表。

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

|  Name   | Default Action                       |  通常的用例                       |
|:--------|:-------------------------------------|:---------------------------------|
| SIGINT  | Terminate Process (Can be caught)    | Tell the process to stop nicely  |
| SIGQUIT | Terminate Process (Can be caught)    | Tells the process to stop harshly|
| SIGSTOP | Stop Process (Cannot be caught)      | Stops the process to be continued|
| SIGCONT | Continues a Process                  | Continues to run the process     |
| SIGKILL | Terminate Process (Cannot be caught) | You want your process gone       |