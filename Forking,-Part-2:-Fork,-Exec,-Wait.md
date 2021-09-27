# 圖案
## 以下“exec”範例有什麼作用？
```cpp
#include <unistd.h>
#include <fcntl.h> // O_CREAT, O_APPEND 等。在這定義

int main() {
   close(1); // 關閉標準輸出
   open("log.txt", O_RDWR | O_CREAT | O_APPEND, S_IRUSR | S_IWUSR);
   puts("Captain's log");
   chdir("/usr/include");
   // execl( 可執行文件，可執行文件的參數包括程序名稱和末尾的 NULL )

   execl("/bin/ls", /* Remaining items sent to ls*/ "/bin/ls", ".", (char *) NULL); // "ls ."
   perror("exec failed");
   return 0; // 沒想到
}
```
上面的代碼中沒有錯誤檢查（我們假設 close、open、chdir 等按預期工作）。
* Open: 將使用最低可用的文件描述符(例如 1 );標準輸出到日誌文件。
* chdir: 修改當前目錄為 “/usr/include”
* execl: 將程序映像替換為 with/bin/ls 並呼叫其 main() 方法
* perror: 我們不期望到達這裡-如果我們做到了，那麼執行失敗。
## 微妙的 forkbomb bug
這段代碼有什麼問題
```cpp
#include <unistd.h>
#define HELLO_NUMBER 10

int main(){
    pid_t children[HELLO_NUMBER];
    int i;
    for(i = 0; i < HELLO_NUMBER; i++){
        pid_t child = fork();
        if(child == -1){
            break;
        }
        if(child == 0){ //我是孩子
             execlp("ehco", "echo", "hello", NULL);
        }
        else{
            children[i] = child;
        }
    }

    int j;
    for(j = 0; j < i; j++){
        waitpid(children[j], NULL, 0);
    }
    return 0;
}
```
我們拼錯了`ehco`，所以無法`exec`。這意味著什麼?而不是創建 10 個進程，我們只是創建了 2**10 個進程， fork bombing 我們的機器。我們如何預防這種情況?在執行結束後設置一個出口，這樣萬一執行失敗，我們就不會用 fork bombing 我們的機器。
## 孩子從父母那裡繼承了什麼？
* 打開 file handles。如果父進程稍後尋找，比如說，回到文件的開頭，那麼這也會影響子進程(反之亦然)。
* 信號處理程序
* 當前工作目錄
* 環境變量

有關詳細信息，請參閱[fork手冊](https://linux.die.net/man/2/fork)。
## 子進程與父進程有什麼不同？
進程標識不同。在呼叫 `getppid()` 的子進程中（注意兩個 “p”）將給出與在父進程中呼叫 getpid() 相同的結果。有關更多詳細信息，請參閱 fork 手冊。
## 我如何等待我的孩子完成？
使用`waitpid `或`wait`。父進程將暫停，直到`wait`（或`waitpid`）返回。請注意，此解釋掩蓋了重新開始的討論。
## 什麼是 fork-exec-wait 模式
一種常見的編程模式是先呼叫`fork`，然後呼叫`exec`和`wait`。原始進程呼叫 fork, fork 創建了一個子進程。然後子進程使用 exec 開始執行一個新程序。同時父進程使用`wait`(或`waitpid`)來等待子進程完成。參見下面的完整代碼示例。
## 如何啟動同時運行的後台進程？
不要等他們!父進程可以繼續執行代碼，而不必等待子進程。注意，在執行 exec 之前，後台進程也可以通過在打開的文件描述符上呼叫`close`來斷開其父進程的輸入和輸出流。

然而，在父進程完成之前完成的子進程可能會變成殭屍進程。查看殭屍頁面了解更多信息。
# 殭屍
## 好父母不會讓孩子變成殭屍！
注意，在這個例子中，“殭屍”一詞揭示了它們實際代表的含義。當一個子進程完成(或終止)時，它仍然佔用內核進程表中的一個槽。而且，它們仍然包含有關被終止的進程的信息，如進程id、退出狀態等(即原始進程的框架仍然保留)。只有當孩子已經被“等待”時，插槽才可用，其餘的信息可以被家長訪問。
一個長時間運行的程序可以通過不斷創建進程而不`wait`-ing它們來創建許多殭屍。
## 殭屍太多會有什麼影響？
最終，內核進程表中的空間將不足以創建新進程。因此`fork()`將會失敗，並可能使系統難以使用/不可能使用——例如，僅僅登錄就需要一個新的進程!
## 系統如何幫助防止殭屍？
一旦進程完成，它的任何子進程都將被分配給“init”——第一個 pid 為 1 的進程。因此，這些子程序將看到getppid() 返回值為 1 。這些孤兒最終會死去，並在短時間內變成殭屍。幸運的是，init 進程會自動等待它的所有子進程，從而從系統中刪除這些殭屍。
## 如何防止殭屍？ （警告：簡化答案）
等著你的孩子！
```cpp
waitpid(child, &status, 0); // 清理並等待我的子進程完成
```
請注意，我們假設獲得 SIGCHLD 事件的唯一原因是孩子已經完成（這並不完全正確 - 有關更多詳細信息，請參閱手冊）。
健壯的實現還將檢查中斷狀態並將上述內容包含在循環中。繼續閱讀以討論更健壯的實現。
## 如何使用 SIGCHLD 異步等待我的孩子？ （先進的）
警告：本節使用我們尚未完全介紹的信號。當子進程完成時，父進程會收到信號 SIGCHLD，因此信號處理程序可以等待進程。下面顯示了一個稍微簡化的版本。
```cpp
pid_t child;

void cleanup(int signal) {
  int status;
  waitpid(child, &status, 0);
  write(1,"cleanup!\n",9);
}
int main() {
   // 在孩子完成之前暫存器會信號處理
   signal(SIGCHLD, cleanup); // 或者更好 - sigaction
   child = fork();
   if (child == -1) { exit(EXIT_FAILURE);}

   if (child == 0) { /* I am the child!*/
     // 做背景的東西，例如呼叫、執行 
   } else { /* I'm the parent! */
      sleep(4); // 所以我們可以看到清理
      puts("Parent is done");
   }
   return 0;
} 
```
然而，上面的例子忽略了幾個微妙的點:
* 可能有多個子進程已經完成，但是父進程只會得到一個 SIGCHLD 信號(信號不排隊)
* SIGCHLD 信號可以出於其他原因發送(例如，子進程被臨時停止)

下面展示了一個更健壯的代碼來收割殭屍。
```cpp
void cleanup(int signal) {
  int status;
  while (waitpid((pid_t) (-1), 0, WNOHANG) > 0) {}
}
```
## 那麼什麼是環境變量呢？
環境變量是系統保留供所有進程使用的變量。您的系統現在已經設置好了！在 Bash 中，您可以檢查其中的一些
```
$ echo $HOME
/home/user
$ echo $PATH
/usr/local/sbin:/usr/bin:...
```
你將如何在 C/C++ 中獲得這些？您可以使用 `getenv `和 `setenv `函數
```cpp
char* home = getenv("HOME"); // 將返回 /home/user
setenv("HOME", "/home/user", 1 /*將覆蓋設置為 true*/ );
```
## 是的，那麼這些環境變量對父/子有何意義？
每個進程都有自己的環境變量字典，這些環境變量被複製到子進程中。也就是說，如果父節點改變了它們的環境變量，那麼它就不會被轉移到子節點，反之亦然。如果您想要執行與父進程(或任何其他進程)不同的環境變量的程序，那麼在 fork-exec-wait 三部曲中，這一點非常重要。

例如，可以編寫一個 C 程序，循環遍歷所有時區，並執行`date`命令打印所有本地的日期和時間。各種類型的程序都使用環境變量，因此修改環境變量非常重要。