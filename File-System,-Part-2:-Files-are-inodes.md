偉大的想法:忘記文件名:“inode”就是文件。

通常認為文件名就是“實際的”文件。它不是!相反，將 inode 視為文件。 inode 保存 meta-information (最後一次訪問、所有權、大小)，並指向用於保存文件內容的磁盤塊。

## 那麼...我們如何實現目錄？

目錄只是名稱到索引節點號的映射。 POSIX 提供了一小組函數來讀取每個條目的文件名和索引節點號(見下面)

讓我們考慮一下它在實際的文件系統中是什麼樣子的。理論上，目錄就像實際的文件一樣。磁盤塊將包含目錄條目或目錄分區。這意味著我們的磁盤塊可以是這樣的

| inode_num | 名稱|
|-----------|------|
| 2043567   | hi.txt |
...

每個目錄條目可以是固定大小，也可以是可變的 c 字符。這取決於特定文件系統如何在較低級別實現它。

## 如何找到文件的 inode 編號？
在 shell 中，使用 `ls`和 `-i` 選項
```
$ ls -i
12983989 dirlist.c		12984068 sandwich.c
```
從 C 調用 stat 函數之一（下面介紹）。
## 如何找出有關文件（或目錄）的 meta-information？
使用 stat 呼叫。例如，要找出我的'notes.txt'文件最後被訪問的時間-
```cpp
struct stat s;
stat("notes.txt", &s);
printf("Last accessed %s", ctime(&s.st_atime));
```
實際上有 `stat`的三個版本；

```cpp
int stat(const char *path, struct stat *buf);
int fstat(int fd, struct stat *buf);
int lstat(const char *path, struct stat *buf);
```
例如，如果您已經有一個與該文件關聯的文件描述符，您可以使用 `fstat`來查找有關該文件的 meta-information

```cpp
FILE *file = fopen("notes.txt", "r");
int fd = fileno(file); /* 只是為了好玩 - 從 C FILE 結構中提取 file descriptor*/
struct stat s;
fstat(fd, & s);
printf("Last accessed %s", ctime(&s.st_atime));
```

我們將在引入符號鏈接時討論第三個調用'lstat'。

除了訪問、創建和修改時間外，統計結構還包括 inode 號碼、文件長度和所有者信息。

```cpp
struct stat {
    dev_t     st_dev;     /* 包含文件的設備 ID */
    ino_t     st_ino;     /* inode 號碼 */
    mode_t    st_mode;    /* 保護*/
    nlink_t   st_nlink;   /* hard links 的號碼 */
    uid_t     st_uid;     /* 所有者的用戶 ID */
    gid_t     st_gid;     /* 所有者的 group ID*/
    dev_t     st_rdev;    /* 設備 ID（如果是特殊文件） */
    off_t     st_size;    /* 總大小，以字節為單位 */
    blksize_t st_blksize; /* 文件系統 I/O 的塊大小 */
    blkcnt_t  st_blocks;  /* 分配的 512B 塊數 */
    time_t    st_atime;   /* 最後訪問時間 */
    time_t    st_mtime;   /* 最後修改時間 */
    time_t    st_ctime;   /* 上次狀態改變的時間 */
};
```
## 如何列出目錄的內容？
讓我們編寫我們自己的 'ls' 版本來列出目錄的內容。
```cpp
#include <stdio.h>
#include <dirent.h>
#include <stdlib.h>
int main(int argc, char **argv) {
    if(argc == 1) {
        printf("Usage: %s [directory]\n", *argv);
        exit(0);
    }
    struct dirent *dp;
    DIR *dirp = opendir(argv[1]);
    while ((dp = readdir(dirp)) != NULL) {
        puts(dp->d_name);
    }

    closedir(dirp);
    return 0;
}
```
## 如何讀取目錄的內容？
答:使用`opendir`, `readdir`, `closedir`
例如，下面是`ls`的一個非常簡單的實現，用於列出目錄的內容。
```cpp
#include <stdio.h>
#include <dirent.h>
#include <stdlib.h>
int main(int argc, char **argv) {
    if(argc ==1) {
        printf("Usage: %s [directory]\n", *argv);
        exit(0);
    }
    struct dirent *dp;
    DIR *dirp = opendir(argv[1]);
    while ((dp = readdir(dirp)) != NULL) {
        printf("%s %lu\n", dp-> d_name, (unsigned long)dp-> d_ino );
    }

    closedir(dirp);
    return 0;
}
```
注意：在調用 fork() 之後，（XOR）父或子可以使用 readdir()、rewinddir() 或 seekdir()。如果父母和孩子都使用上述內容，則行為未定義。

## 如何檢查文件是否在當前目錄中？
例如，要查看特定目錄是否包含文件（或文件名）'name'，我們可以編寫以下代碼。 （提示：你能發現錯誤嗎？）

```cpp
int exists(char *directory, char *name)  {
    struct dirent *dp;
    DIR *dirp = opendir(directory);
    while ((dp = readdir(dirp)) != NULL) {
        puts(dp->d_name);
        if (!strcmp(dp->d_name, name)) {
 	    return 1; /* 找到了*/
        }
    }
    closedir(dirp);
    return 0; /* 沒找到*/
}
```

上面的代碼有一個微妙的錯誤:它洩露了資源!如果找到了匹配的文件名，那麼'closedir'永遠不會作為早期返回的一部分被呼叫。 opendir 打開的任何文件描述符和分配的任何內存都不會被釋放。這意味著進程最終將耗盡資源，並且`open`或`opendir`調用將失敗。

解決方法是確保釋放每個可能的代碼路徑中的資源。在上面的代碼中，這意味著在 `retrun 1`之前呼叫`closedir`。忘記釋放資源是一個常見的 C 編程錯誤，因為在 C 語言中沒有支持確保資源總是與所有代碼路徑一起釋放。

## 使用 readdir 有什麼問題？例如遞歸搜索目錄？
這裡有兩個主要的問題和一個需要考慮的問題:`readdir`函數返回"。(當前目錄)和".."(父目錄)。如果您正在尋找子目錄，則需要顯式地排除這些目錄。

對於許多應用程序來說，在遞歸搜索子目錄之前，首先檢查當前目錄是合理的。這可以通過將結果存儲在鍊錶中或重新設置目錄結構以從頭開始來實現。

最後一個注意事項:`readdir`不是線程安全的!對於多線程搜索使用`readdir_r`，它要求調用者傳入一個現有的不同結構體的位址。

有關詳細信息，請參閱 readdir 的手冊。

## 如何確定目錄條目是否為目錄？

Ans:使用`S_ISDIR`檢查存儲在 stat 結構中的模式位

使用`S_ISREG`來檢查文件是否為常規文件，

```cpp
struct stat s;
if (0 == stat(name, &s)) {
    printf("%s ", name);
    if (S_ISDIR( s.st_mode)) puts("is a directory");
    if (S_ISREG( s.st_mode)) puts("is a regular file");
} else {
    perror("stat failed - are you sure I can read this file's meta data?");
}
```
## 目錄也有 inode 嗎？

是的!不過，更好的理解方式是，目錄(像文件一樣)是一個 inode (包含一些數據——目錄名和 inode 內容)。它只是一種特殊的 inode。

從[維基百科](https://en.wikipedia.org/wiki/Inode):

> Unix 目錄是關聯結構的列表，每個關聯結構包含一個文件名和一個索引節點號。

記住，inode 不包含文件名——只包含其他文件元數據。

## 如何讓同一個文件出現在我的文件系統中的兩個不同位置？

首先要記住一個文件名!=文件。將inode視為“文件”，將目錄視為名稱列表，每個名稱映射到一個 inode 編號。其中一些索引節點可能是常規文件索引節點，其他的可能是目錄索引節點。

如果文件系統上已經有一個文件，可以使用'ln'命令創建到同一 inode 的另一個鏈接
```
$ ln file1.txt blip.txt
```
但是 blip.txt 是同一個文件；如果我編輯 blip 我正在編輯與“file1.txt！”相同的文件我們可以通過顯示兩個文件名引用同一個 inode 來證明這一點：

```
$ ls -i file1.txt blip.txt
134235 file1.txt
134235 blip.txt
```
這些類型的鏈接（又名目錄條目）稱為“硬鏈接” 等效的 C 呼叫是 `link`

```cpp
link(const char *path1, const char *path2);

link("file1.txt", "blip.txt");
```
為簡單起見，上面的示例在同一目錄內創建了硬鏈接，但可以在同一文件系統內的任何位置創建硬鏈接。

## 當我 `rm`（刪除）一個文件時會發生什麼？
當您刪除文件(使用`rm`或`unlink`)時，您正在從目錄中刪除一個 inode 引用。但是，仍然可以從其他目錄引用 inode。為了確定文件的內容是否仍然需要，每個 inode 都保留一個引用計數，每當創建或銷毀新鏈接時都會更新這個引用計數。

## 案例研究：最大限度減少文件重複的備份軟件
硬鏈接的一個示例是有效地在不同時間點創建文件系統的多個歸檔。一旦存檔區域擁有特定文件的副本，那麼以後的存檔就可以重用這些存檔文件，而不必創建重複文件。蘋果的“時間機器”軟件做到了這一點。

## 我可以創建到目錄和常規文件的硬鏈接嗎？

不。是的。不是真的…其實你並不想這麼做，對吧?POSIX 標准說不可以!`ln`命令只允許 root 執行此操作，並且只有在您提供了 `-d` 選項的情況下才會這樣做。然而，即使是根用戶也可能無法執行此操作，因為大多數文件系統都阻止它!

## 為什麼 POSIX 會阻止到目錄的硬鏈接？
文件系統的完整性假設目錄結構(不包括我們將在後面討論的軟鏈接)是一個可以從根目錄訪問的非循環樹。如果允許目錄鏈接，則強製或驗證此約束的代價會很大。破壞這些假設可能會導致文件完整性工具無法修復文件系統。遞歸搜索可能永遠不會終止，目錄可以有多個父目錄，但".."只能引用單個父目錄。總之，這是個壞主意。
