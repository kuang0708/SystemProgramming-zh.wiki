## 操作系統如何將我的進程和庫加載到內存中？
它將可執行文件和庫文件內容映射到進程的地址空間。如果許多程序只需要對同一個文件(例如 C library /bin/bash)進行讀訪問，那麼相同的物理內存可以在多個進程之間共享。

程序可以使用相同的機制將文件直接映射到內存中。

## 如何將檔案映射到內存中
下面展示了一個將文件映射到內存中的簡單程序。需要注意的重點是:

* `mmap`需要一個文件描述符，因此我們需要首先`open`文件
* `mmap`僅適用於 `lseek `able file descriptors，即“真實”文件，而不適用於管道或套接字
* 我們尋求我們想要的大小，並寫入一個字節，以確保文件有足夠的長度(如果沒有這樣做，您的程序將在試圖訪問文件時接收到 SIGBUS)。 `ftruncate `也可以。
* 完成後，調用`munmap`從內存中取消文件的映射

這個示例還顯示了預處理器常量“LINE”和“FILE”，它們保存當前正在編譯的文件的當前行號和文件名。

```cpp
#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <sys/mman.h>
#include <fcntl.h>
#include <unistd.h>
#include <errno.h>
#include <string.h>


int fail(char *filename, int linenumber) { 
  fprintf(stderr, "%s:%d %s\n", filename, linenumber, strerror(errno)); 
  exit(1);
  return 0; /*讓編譯器開心 */
}
#define QUIT fail(__FILE__, __LINE__ )

int main() {
  // 我們想要一個足夠大的文件來容納 10 個整數
  // 儘管映射實際上被四捨五入為頁面大小的倍數（x86 Linux 上為 4kB）
  int size = sizeof(int) * 10;

  int fd = open("data", O_RDWR | O_CREAT | O_TRUNC, 0600); //6 = read+write for me!

  lseek(fd, size, SEEK_SET);
  write(fd, "A", 1);
  
  void *addr = mmap(NULL, size, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
  printf("Mapped at %p\n", addr);
  if (addr == (void*) -1 ) QUIT;
  
  int *array = addr;
  array[0] = 0x12345678;
  array[1] = 0xdeadc0de;

  munmap(addr, size);
  close(fd);
  return 0;
  
}
```
我們的二進制文件的內容可以使用 hexdump 列出

```
$ hexdump data
0000000 78 56 34 12 de c0 ad de 00 00 00 00 00 00 00 00
0000010 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
0000020 00 00 00 00 00 00 00 00 41   
```
細心的讀者可能會注意到我們的整數是以最低有效字節格式寫入的(因為這是 CPU 的字節順序)，並且我們分配了一個多了一個字節的文件!

`PROT_READ | PROT_WRITE`選項指定虛擬內存保護。選項`PROT_EXEC`(這裡沒有使用)可以設置為允許 CPU 在內存中執行指令(例如，如果你映射一個可執行文件或庫，這將很有用)。

## `read`+`write`和`mmap`的區別

在 Linux 上，這些方法之間的相似之處多於不同點。在這兩種情況下，文件實際上是在讀取或寫入之前加載到磁盤緩存中，並且寫入首先直接執行在磁盤緩存中的頁面，而不是在硬盤上。操作系統最終會將磁盤緩存與磁盤同步;您可以使用 `sync`(或其變體)請求它立即這樣做。

但是，`mmap`允許進程直接訪問存儲在頁面緩存中的物理內存。它通過將進程頁表條目映射到磁盤緩存中找到的相同頁幀來實現這一點。另一方面，`read`必須首先將數據從磁盤加載到頁緩存，然後將數據從頁緩存複製到用戶空間緩衝區(`write`做同樣的事情，但方向相反)。

缺點是，在進程地址空間和頁面緩存之間創建這種映射需要進程創建許多新的頁面表，並在首次訪問文件頁面時導致額外的(次要的)頁面錯誤。

## 內存映射文件有什麼好處
對於許多應用程序，其主要優點是:

* 簡化編碼-文件數據立即可用，就好像它都在主存儲器中一樣。不需要將傳入的數據解析為塊，並將其存儲在新的內存結構中，如緩衝區。
* 共享文件——當在多個進程之間共享相同的數據時，內存映射文件特別方便。
* 更低的內存壓力——當資源緊張時，內核可以很容易地將磁盤緩存中的數據從主內存中刪除，並放到後備磁盤存儲中(乾淨的頁面甚至不需要寫回磁盤)。另一方面，將大文件加載到緩衝區最終將迫使內核將這些頁面(甚至是乾淨的頁面)存儲在交換空間中，而交換空間可能會耗盡。

注意對於簡單的順序處理,內存映射文件並不一定比標準的基於流的方法`read`,`fscanf`,等等,主要原因是次要的頁面錯誤,頁面緩存從磁盤加載數據是更嚴格的比從一個緩衝區復製到另一個性能瓶頸。

## 如何在父進程和子進程之間共享內存？
簡單 - 在沒有文件的情況下使用 `mmap`- 只需指定 `MAP_ANONYMOUS`和 `MAP_SHARED` 選項！

```cpp
#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <sys/mman.h> /* mmap() 在這個標頭檔中定義 */
#include <fcntl.h>
#include <unistd.h>
#include <errno.h>
#include <string.h>

int main() {
  
  int size = 100 * sizeof(int);  
  void *addr = mmap(0, size, PROT_READ | PROT_WRITE, MAP_SHARED | MAP_ANONYMOUS, -1, 0);
  printf("Mapped at %p\n", addr);
  
  int *shared = addr;
  pid_t mychild = fork();
  if (mychild > 0) {
    shared[0] = 10;
    shared[1] = 20;
  } else {
    sleep(1); // 稍後我們將討論同步
    printf("%d\n", shared[1] + shared[0]);
  }

  munmap(addr,size);
  return 0;
}
```

## 我可以為 IPC 使用共享內存嗎？
是的!作為一個簡單的示例，您可以只保留幾個字節，並在希望子進程退出時更改共享內存中的值。共享匿名內存是一種非常有效的進程間通信形式，因為不存在復制、系統調用或磁盤訪問開銷——兩個進程實際上共享相同的主內存物理框架。

另一方面，共享內存，如多線程，為數據競爭創造了空間。共享可寫內存的進程可能需要使用同步原語(比如互斥)來防止這種情況發生。