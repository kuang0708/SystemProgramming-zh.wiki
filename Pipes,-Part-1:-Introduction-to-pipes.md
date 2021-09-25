## 甚麼是 IPC?
進程間通信是指一個進程與另一個進程通信的任何方式。您已經看到了這種虛擬內存的一種形式!一塊虛擬內存可以在父級和子級之間共享，從而實現通信。你可能想用`pthread_mutexattr_setpshared(&attrmutex, PTHREAD_PROCESS_SHARED)`包裝內存;互斥鎖(或進程範圍的互斥鎖)以防止競爭條件。

IPC 還有更多的標準方式，比如管道!考慮一下你是否在終端中輸入了以下內容
```cpp
$ ls -1 | cut -d'.' -f1 | uniq | sort | tee dir_contents
```
下面的代碼是做什麼的(它真的不重要，所以如果你想跳過它)?`ls`是當前目錄(-1表示每行輸出一個條目)。然後，`cut`命令獲取第一個週期之前的所有內容。 Uniq 確保所有行都是 Uniq ，對它們進行排序，然後 tee 輸出到一個文件。

重要的部分是 bash 創建 5 個獨立的進程，並用管道連接它們的標準輸出/標準 din，路徑看起來像這樣。

(0) ls (1) - > (0) (1 )------->( 0) uniq(1) - >(0)排序(1)- >(0)三通(1)

管道中的數字是每個進程的文件描述符，箭頭表示重定向或管道輸出的位置。
## 什麼是 pipe?
POSIX pipe 幾乎與它真正的對等體一樣—您可以在一端填充字節，它們將以相同的順序出現在另一端。然而，與真正的 pipe 不同的是，流總是在相同的方向上，一個文件描述符用於讀取，另一個用於寫入。`Pipe `系統調用用於創建 pipe。
```cpp
int filedes[2];
pipe (filedes);
printf("read from %d, write to %d\n", filedes[0], filedes[1]);
```
這些 file descriptors 可用於 `read`-
```cpp
// 去讀...
char buffer[80];
int bytesread = read(filedes[0], buffer, sizeof(buffer));
```
然後 `write`
```cpp
write(filedes[1], "Go!", 4);
```
## 如何使用 pipe 與子進程通信？
使用管道的一種常見方法是在分叉之前創建管道。

```cpp
int filedes[2];
pipe (filedes);
pid_t child = fork();
if (child > 0) { /* 我必須是 parent  */
    char buffer[80];
    int bytesread = read(filedes[0], buffer, sizeof(buffer));
    // 對讀取的字節做一些事情  
}
```
然後孩子可以向父母發送一條消息：
```cpp
if (child == 0) {
   write(filedes[1], "done", 4);
}
```
## 我可以在單個進程中使用 pipes 嗎？
簡短回答：是的，但我不知道你為什麼要大聲笑！
 這是一個向自身發送消息的示例程序：
```cpp
#include <unistd.h>
#include <stdlib.h>
#include <stdio.h>

int main() {
    int fh[2];
    pipe(fh);
    FILE *reader = fdopen(fh[0], "r");
    FILE *writer = fdopen(fh[1], "w");
    // Hurray 現在我可以使用 printf 而不是使用低等級 read() write()
    printf("Writing...\n");
    fprintf(writer,"%d %d %d\n", 10, 20, 30);
    fflush(writer);
    
    printf("Reading...\n");
    int results[3];
    int ok = fscanf(reader,"%d %d %d", results, results + 1, results + 2);
    printf("%d values parsed: %d %d %d\n", ok, results[0], results[1], results[2]);
    
    return 0;
}
```
以這種方式使用 pipe 的問題是，寫入 pipe 會阻塞，也就是說，pipe 只有有限的緩衝容量。如果 pipe 滿了，寫入進程就會阻塞!緩衝區的最大大小取決於系統;從 4KB 到 128KB 的典型值。
```cpp
int main() {
    int fh[2];
    pipe(fh);
    int b = 0;
    #define MESG "..............................."
    while(1) {
        printf("%d\n",b);
        write(fh[1], MESG, sizeof(MESG))
        b+=sizeof(MESG);
    }
    return 0;
}
```