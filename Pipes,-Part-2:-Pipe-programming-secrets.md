# Pipe 陷阱
這是一個不起作用的完整示例！孩子一次從 pipe 中讀取一個字節並將其打印出來 - 但我們從未看到消息！你明白為什麼嗎？
```cpp
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <signal.h>

int main() {
    int fd[2];
    pipe(fd);
    // 您必須從 fd[0] 讀取並從 fd[1] 寫入
    printf("Reading from %d, writing to %d\n", fd[0], fd[1]);

    pid_t p = fork();
    if (p > 0) {
        /* 我有一個孩子，所以我是父母**/
        write(fd[1],"Hi Child!",9);

        /* 別忘記你的小孩*/
        wait(NULL);
    } else {
        char buf;
        int bytesread;
        // 一次讀取一個字節。
        while ((bytesread = read(fd[0], &buf, 1)) > 0) {
            putchar(buf);
        }
    }
    return 0;
}

```
Parent 點發送字節 `H,i,(space),C...!`進入管道(如果管道滿了，這可能會堵塞)。子進程開始每次讀取一個字節的管道。在上述情況下，子進程將讀取並打印每個字符。然而，它永遠不會離開 while 迴圈!當沒有字符可讀時，它就會阻塞並等待更多字符。

調用`putchar`將字符寫出來，但我們從不刷新 `stdout `緩衝區。我們已經把消息從一個進程傳送到另一個進程，但還沒有打印出來。要查看消息，我們可以刷新緩衝區，例如`fflush(stdout)`(或者`printf("\n"`)，如果輸出要到終端)。更好的解決方案還應該通過檢查消息結束標記來退出迴圈，
```cpp
        while ((bytesread = read(fd[0], &buf, 1)) > 0) {
            putchar(buf);
            if (buf == '!') break; /* 訊息結束 */
        }
```
當子進程退出時，消息將刷新到終端。
## 想在 printf 和 scanf 中使用管道嗎？使用 fdopen！
POSIX 文件描述符是簡單的整數 0,1,2,3 …在 C 庫級別，C 用一個緩衝區和有用的函數(如 printf 和 
 scanf)包裝它們，因此我們可以輕鬆地打印或解析整數、字符串等。如果你已經有了一個文件描述符，那麼你可以使用`fopen`將它“包裝”到 File 指針中:
```cpp
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>

int main() {
    char *name = "Fred";
    int score = 123;
    int filedes = open("mydata.txt", O_CREAT, S_IWUSR | S_IRUSR);

    FILE *f = fdopen(filedes, "w");
    fprintf(f, "Name:%s Score:%d\n", name, score);
    fclose(f);
```
對於寫入文件，這是不必要的——只需使用 `fopen`，它的作用與 `open `和 `fdopen `相同。但是對於管道，我們已經有了一個文件描述符——所以現在是使用 `fdopen `的好時機！

下面是一個使用管道的完整示例，它幾乎可以工作!你能發現錯誤嗎?提示:父節點從不打印任何東西!
```cpp
#include <unistd.h>
#include <stdlib.h>
#include <stdio.h>

int main() {
    int fh[2];
    pipe(fh);
    FILE *reader = fdopen(fh[0], "r");
    FILE *writer = fdopen(fh[1], "w");
    pid_t p = fork();
    if (p > 0) {
        int score;
        fscanf(reader, "Score %d", &score);
        printf("The child says the score is %d\n", score);
    } else {
        fprintf(writer, "Score %d", 10 + 10);
        fflush(writer);
    }
    return 0;
}
```
注意，一旦子節點和父節點都退出，(未命名的)管道資源就會消失。在上面的例子中，子節點將發送字節，而父節點將從管道接收字節。然而，沒有行尾字符被發送，所以`fscanf`將繼續請求字節，因為它正在等待行尾，即它將永遠等待!修復方法是確保發送一個換行符，以便`fscanf`將返回。
```cpp
change:   fprintf(writer, "Score %d", 10 + 10);
to:       fprintf(writer, "Score %d\n", 10 + 10);
```
## 那麼我們是否也需要`fflush`呢？
是的，如果您希望您的字節被立即發送到管道!在本課程的開始，我們假設文件流總是行緩衝，即 C 庫將刷新它的緩衝區，每次你發送一個換行字符。實際上，這只適用於終端流——對於其他文件流，C 庫試圖通過只在內部緩衝區滿或文件關閉時刷新來提高性能。
## 我什麼時候需要兩個 pipes?
如果您需要異步向子節點發送數據和​​從子節點異步發送數據，則需要兩個管道（每個方向一個）。否則孩子會試圖讀取自己的數據給父母（反之亦然）！
## 關閉 pipes 問題
當沒有進程正在偵聽時，進程會收到信號 SIGPIPE！從 pipe(2) 手冊 -
```
如果所有指向管道讀端的文件描述符都已關閉，
那麼write(2)將導致為調用進程生成SIGPIPE信號。
``` 
提示:注意只有作者(而不是讀者)可以使用這個信號。要通知讀者一個寫入器正在關閉管道的末端，您可以編寫自己的特殊字節(例如 0xff)或消息(“`Bye!`”)

這裡有一個捕捉這個不工作信號的例子!你知道為什麼嗎?
```cpp
#include <stdio.h>
#include <stdio.h>
#include <unistd.h>
#include <signal.h>

void no_one_listening(int signal) {
    write(1, "No one is listening!\n", 21);
}

int main() {
    signal(SIGPIPE, no_one_listening);
    int filedes[2];
    
    pipe(filedes);
    pid_t child = fork();
    if (child > 0) { 
        /* 我必須是家長。關閉 pipe 的監聽端 */
        /* 我不監聽了!*/
        close(filedes[0]);
    } else {
        /* 孩子將消息寫入 pipe */
        write(filedes[1], "One", 3);
        sleep(2);
        // 此寫入會生成 SIGPIPE 嗎？
        write(filedes[1], "Two", 3);
        write(1, "Done\n", 5);
    }
    return 0;
}
```
上面代碼中的錯誤是仍然有管道的讀取器!子進程仍然打開管道的第一個文件描述符，還記得規範嗎?所有讀者必須關閉。

當分叉時，通常的做法是關閉子進程和父進程中每個 pipe 的不必要的(未使用的)端。例如，Parent 管道可能關閉讀取端，子管道可能關閉寫入端(如果有兩個 pipes，則相反)

## 什麼是填充管道？當管道變滿時會發生什麼？
當寫入器向管道寫入太多內容，而讀取器沒有讀取任何內容時，管道就會被填滿。當管道滿時，所有寫操作都會失敗，直到發生讀操作。即使這樣，如果管道只剩下一點空間，但不足以容納整個消息，寫操作也可能部分失敗。

為了避免這種情況，通常要做兩件事。要麼增大管道的尺寸。或者更常見的是，修復您的程序設計，以便不斷地讀取管道。
## 管道進程安全嗎？
是的!管道寫是原子的，直到管道的大小。這意味著，如果兩個進程試圖寫入同一個管道，內核就有內部互斥對象，它將鎖定該管道，執行寫入操作並返回。唯一的問題是什麼時候管道就要滿了。如果兩個進程正在嘗試寫入，而管道只能滿足部分寫入，則該管道寫入不是原子的——要小心!
## 管道的使用壽命
未命名管道(到目前為止我們看到的那種)存在於內存中(不佔用任何磁盤空間)，是一種簡單而有效的進程間通信(IPC)形式，對流數據和簡單消息非常有用。一旦所有進程關閉，管道資源就會被釋放。

未命名管道的另一種替代方法是使用`mkfifo`創建的命名管道。
# 命名管道
## 如何創建命名管道？
從命令行： `mkfifo `從 C:` int mkfifo(const char *pathname, mode_t mode);`
給它指定路徑名和操作模式，它就可以運行了!命名管道不會佔用磁盤空間。當您有一個命名管道時，操作系統本質上告訴您的是，它將創建一個引用命名管道的未命名管道，就是這樣!沒有額外的魔法。如果進程在沒有分叉的情況下啟動(這意味著對於未命名的管道，沒有辦法將文件描述符傳遞給子進程)，這只是為了方便編程。
## 為甚麼我的管道 hanging?
讀寫掛在命名管道上，直到至少有一個讀者和一個作者，拿這個
```cpp
1$ mkfifo fifo
1$ echo Hello > fifo
# 這將掛起，直到我在另一個終端或另一個進程上執行此操作
2$ cat fifo
Hello
```
在內核阻塞的命名管道上調用任何 `open`，直到另一個進程調用相反的打開。意思是，echo 調用 `open(.., O_WRONLY)` 但阻塞直到 cat 調用 `open(.., O_RDONLY)`，然後允許程序繼續。
## 命名管道的競爭條件。
以下程序有什麼問題？
```cpp
// 程序 1

int main() {
    int fd = open("fifo", O_RDWR | O_TRUNC);
    write(fd, "Hello!", 6);
    close(fd);
    return 0;
}

// 程序 2
int main() {
    char buffer[7];
    int fd = open("fifo", O_RDONLY);
    read(fd, buffer, 6);
    buffer[6] = '\0';
    printf("%s\n", buffer);
    return 0;
}
```
由於競爭條件，這可能永遠不會打印 hello。因為您在第一個進程中以兩種權限打開了管道，所以 open 不會等待讀取器，因為您告訴操作系統您是一個讀取器!有時它看起來是有效的，因為代碼的執行看起來像這樣。

| 程序 1 | 程序 2 |
|-----------|-----------|
|  open(O_RDWR) & write()  |           |
|           |   open(O_RDONLY) & read()  |
|  close() & exit()   |           |
|           | print() & exit() |


有時不會

| 程序 1 | 程序 2 |
|-----------|-----------|
|  open(O_RDWR) & write()  |           |
|  close() & exit()   |  (Named pipe is destroyed)  |
|   (Blocks indefinitely)        |    open(O_RDONLY)       |

