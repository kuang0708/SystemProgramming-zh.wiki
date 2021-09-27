## 警告字
進程分叉是一個非常強大(也非常危險)的工具。如果你搞砸了，造成了一個分叉炸彈(稍後在本頁解釋)，你可以使整個系統崩潰。為了減少這種情況的發生，將最大進程數限制為一個小數目，例如在命令行中輸入`ulimit - u40`。注意，這個限制只針對用戶，這意味著如果您 fork bomb ，那麼您將無法殺死剛剛創建的所有進程，因為呼叫 killall 需要您的 shell fork()…[具有諷刺意味的](https://imgur.com/gallery/wefaH)是吧?我們能做些什麼呢。一種解決方案是事先生成另一個shell實例作為另一個用戶(例如根用戶)，然後從那裡終止進程。另一種方法是使用內置的`exec`命令殺死所有用戶進程(注意，您只有一次機會)。最後，你可以重新啟動系統:)

在測試 fork() 代碼時，請確保您對所涉及的機器具有 root 和/或物理訪問權限。如果您必須遠程處理 fork() 代碼，請記住 kill -9-1 將在緊急情況下拯救您。

TL;DR：如果您沒有做好準備，Fork 可能會非常危險。你被警告了
# 介紹: Fork
## Fork 有甚麼作用?
`fork `系統呼叫克隆當前進程以創建一個新進程。它通過複製現有進程的狀態來創建一個新進程(子進程)，但有一些小的差異(將在下面討論)。子進程不是從主進程開始的。相反，它會像父進程一樣從`fork()`返回。
順便說一下，在舊的 UNIX 系統中，父進程的整個位址空間都是直接複製的(無論資源是否被修改)。現在，內核[執行寫時複製](https://en.wikipedia.org/wiki/Copy-on-write)，這節省了大量資源，同時非常節省時間。
## `fork()`有甚麼簡單的例子?
這是一個非常簡單的例子...
```cpp
printf("I'm printed once!\n");
fork();
// 現在有兩個進程在運行
// 每個進程都會打印出下一行
printf("You see this line twice!\n");
```
## 為什麼這個例子打印 42 兩次？
下面的程序輸出 42 兩次 - 但 `fork()` 在 `printf `之後！？為什麼？
```cpp
#include <unistd.h> /*fork declared here*/
#include <stdio.h> /* printf declared here*/
int main() {
   int answer = 84 >> 1;
   printf("Answer: %d", answer);
   fork();
   return 0;
}
```
`printf`行只執行一次，但是請注意，打印的內容沒有刷新到標準輸出(沒有打印換行，我們沒有呼叫`fflush`，也沒有更改緩沖模式)。因此，輸出文本仍在進程內存中等待發送。當`fork()`被執行時，整個進程的內存被複製，包括buffer。因此，子進程以一個非空的輸出緩衝區啟動，當程序退出時，該緩衝區將被刷新。
## 你如何編寫對父進程和子進程不同的代碼？
檢查 `fork()` 的回傳值。
如果 fork() 返回 -1，則意味著在創建新子進程中出現了問題。應該檢查存儲在 errno 中的值，以確定發生了什麼類型的錯誤;常見的一個包括 EAGAIN 和 ENOMEM (檢查[這個頁面](https://pingprod.fnal.gov:9031/idp/SSO.saml2?SAMLRequest=hZJfT8IwFMW%2FytL3sXUCuoYtmQwSEvwTpj74Yuq4QJOtrb0d6Le3HRHxBZ%2Ba3J7Tnt9pJ8jbRrOiszu5go8O0AafbSOR9RsZ6YxkiqNAJnkLyGzNquJuyZJBzLRRVtWqIWeWyw6OCMYKJUmwKDPyFs%2FKJE2GtLy%2BocWsmJZ0OBrP49s0Scfj6WxMghcw6PQZcXZnQuxgIdFyad0oTmgYp2GSPNGYjSijw1cSlI5BSG57185ajSyKtJBbF3c92EjeDLZqz9L4ikZiraOqehj45AkJpkoi%2BJMvMdRHEas7Y9wailY3ohaWBHNlauirzMiGNwg%2B8KNjFns4TYqfCvxlXQumArMXNTyvlr9x90KHB3i3tI7pKXLUQtMoGWmFdgWofQ6ST3x21hdj8ov%2BSXQunRxf%2Ft7xLcpH5RC%2BPEDL%2F8H3E7EON72UWcMlCleDA3PhDlMD3DpYazogUX688u%2F%2Fyr8B&RelayState=https%3A%2F%2Fwww-numi.fnal.gov%2Foffline_software%2Fsrt_public_context%2FWebDocs%2FErrors%2Funix_system_errors.html&SigAlg=http%3A%2F%2Fwww.w3.org%2F2001%2F04%2Fxmldsig-more%23rsa-sha256&Signature=chpbyqkRZRVB12uV90AVJa6Q6hgro%2Bj9qYN%2BaHUL9O6Vn52HSax59pP27QLuU4P3dxQkg9t6sZtAV0PvD%2BGSoEtdvEfhfEYzReaHV5g0q3HeVEL8vQNORFEMxnUl2ayrYZ4BjsaTcINZ58p0poyDh2RmacCzJQO0%2B6poG1nhAdtCm7cNYJvsLZxx6hqwa%2F6jiuiJQCetNdBgJGQmDOrm5Lf3qAyfFljHcZcPz7ZvHWhbM9nsMfVN0Cgn%2FTQ0EiChOjhnlg3Cr15xzFJlzAfpYUiEfmyJ%2B0v%2BYw17xkhheHw8dv04cdWMNMfrBv0Kq6VgNNWcfXIW9QuHTWYmfjNfpQ%3D%3D)以獲得錯誤的描述)。
同樣，回傳值 0 表示我們在子進程中，而正整數表示我們在父進程中。 fork() 返回的正值作為子進程的進程 ID (pid) 給出。
這是記住哪個是哪個的一種方法：
子進程可以通過呼叫 `getppid()` 找到它的父進程——被複製的原始進程——因此不需要從 `fork()` 獲得任何額外的返回信息。然而，父進程只能從 `fork `的返回值中找到新子進程的 id:
```cpp
pid_t id = fork();
if (id == -1) exit(1); // fork failed 
if (id > 0)
{ 
// 我是原來的父母
// 我剛剛創建了一個 id 為“id”的子進程
// 使用 waitpid 等待子進程完成
} else { // returned zero
// 我一定是新產出的子進程
}
```
## 甚麼是 fork bomb ?
“fork bomb” 是指您嘗試創建無限數量的進程。一個簡單的例子如下所示:
```cpp
while (1) fork();
```
當系統試圖為大量準備運行的進程分配CPU時間和內存時，這通常會導致系統幾乎處於停頓狀態。註釋:系統管理員不喜歡 fork bomb，可能會設置每個用戶可以擁有的進程數量的上限，或者可能會撤銷登錄權限，因為這會對其他用戶的程序造成乾擾。您還可以使用`setrlimit()`來限制創建的子進程的數量。
fork bomb 不一定是惡意的 - 它們偶爾會由於學生編碼錯誤而發生
Angrave 認為 Matrix 三部曲，其中機器和人最終共同努力擊敗倍增的 Agent-Smith，是基於 AI-driven fork-bomb的電影情節。
# 等待與執行
## 父進程如何等待子進程完成？
使用 `waitpid `(或 `wait`).
```cpp
pid_t child_id = fork();
if (child_id == -1) { perror("fork"); exit(EXIT_FAILURE);}
if (child_id > 0) { 
  //我們有一個孩子！獲取他們的 exit 代碼
  int status; 
  waitpid( child_id, &status, 0 );
  // 代碼未顯示以從孩子那裡獲取退出狀態
} else { // 在 孩子裡面 ...
  // 開始計算
  exit(123);
}
```
## 我可以讓子進程執行另一個程序嗎？
是的。在 forking 之後使用一個[`exec`](https://man7.org/linux/man-pages/man3/exec.3.html)函數。函數的`exec`集將進程映像替換為所呼叫的進程映像。這意味著`exec`呼叫之後的任何代碼行都將被替換。您希望子進程執行的任何其他工作都應該在執行`exec`呼叫之前完成。
[維基百科文章](https://en.wikipedia.org/wiki/Exec_(system_call)#C_language_prototypes)在幫助您理解 exec 系列的名稱方面做得很好
命名方案可以這樣縮短
> 每一個的基礎是 exec (execute)，後面跟著一個或多個字母:
> e -一個指向環境變量的指針陣列顯式地傳遞給新的進程映像。
> l -命令行參數單獨傳遞給函數(列表)。
> p -使用 PATH 環境變量來查找在 file 參數中指定要執行的文件。
> v -命令行參數作為指針陣列(vector)傳遞給函數。
```cpp
#include <unistd.h>
#include <sys/types.h> 
#include <sys/wait.h>
#include <stdlib.h>
#include <stdio.h>

int main(int argc, char**argv) {
  pid_t child = fork();
  if (child == -1) return EXIT_FAILURE;
  if (child) { /* I have a child! */
    int status;
    waitpid(child , &status ,0);
    return EXIT_SUCCESS;

  } else { /* 我是孩子 */
    // 其他版本的 exec 將參數作為陣列傳入
    // 記住第一個 arg 是程序名
    // 最後一個 arg 必須是一個指向 NULL 的字符指標

    execl("/bin/ls", "ls","-alh", (char *) NULL);

    // 如果我們跑出這行，就​​出問題了！
    perror("exec failed!");
  }
}
```
## 執行另一個程序的更簡單方法
使用`system`。以下是如何使用它
```cpp
#include <unistd.h>
#include <stdlib.h>

int main(int argc, char**argv) {
  system("ls");
  return 0;
}
```
`system`將呼叫 fork，執行通過參數傳遞的命令，原始父進程將等待此操作完成。這也意味著`system`是一個阻塞呼叫:父進程不能繼續，直到`system`啟動的進程退出。這可能有用，也可能沒用。而且，`system`實際上會創建一個 shell，然後給它一個字符串，這比直接使用`exec`要多。標準 shell 將使用`PATH`環境變量來搜索與命令匹配的文件名。對於許多簡單的run-this-command問題，使用 system 通常就足夠了，但對於更複雜或微妙的問題，它很快就會受到限制，而且它隱藏了 fork- execute -wait 模式的機制，因此我們鼓勵您學習和使用`fork ``exec`和`waitpid`。
## 最愚蠢的 fork 範例是什麼？
下面顯示了一個有點愚蠢的例子。它會打印什麼？嘗試對您的程序使用多個參數。
```coo
#include <unistd.h>
#include <stdio.h>
int main(int argc, char **argv) {
  pid_t id;
  int status; 
  while (--argc && (id=fork())) {
    waitpid(id,&status,0); /* 等待子孫*/
  }
  printf("%d:%s\n", argc, argv[argc]);
  return 0;
}
```
驚人的平行表觀-O(N) sleepsort 是今天的愚蠢贏家。 2011 年首次在 4chan 上發布。這種可怕但有趣的排序算法的一個版本如下所示。
```cpp
int main(int c, char **v)
{
        while (--c > 1 && !fork());
        int val  = atoi(v[c]);
        sleep(val);
        printf("%d\n", val);
        return 0;
}
```
注意：由於系統調度程序的工作方式，該算法實際上不是 O(N)。儘管有每個進程以 O(log(N)) 運行的並行算法，但遺憾的是這不是其中之一。
## 子進程與父進程有什麼不同？
主要區別包括：
* 由`getpid()`返回的進程id。由`getppid()`返回的父進程id。
* 當子進程完成時，父進程通過信號SIGCHLD得到通知，反之則不然。
* 子節點不繼承掛起信號或計時器警報。有關完整列表，請參閱[fork手冊頁](https://man7.org/linux/man-pages/man2/fork.2.html)
# 子進程共享打開的 filehandles？
是的！事實上，兩個進程都使用相同的底層內核文件描述符。例如，如果一個進程將隨機訪問位置倒回到文件的開頭，則兩個進程都會受到影響。
child 和 parent 都應該分別`close`（或 `fclose`）它們的文件描述符或file handle 。
## 如何了解更多信息？
閱讀手冊！
* [fork](https://man7.org/linux/man-pages/man2/fork.2.html)
* [exec](https://man7.org/linux/man-pages/man3/exec.3.html)
* [wait](https://man7.org/linux/man-pages/man2/wait.2.html)
