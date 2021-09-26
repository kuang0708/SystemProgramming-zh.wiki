## 如何確定文件（inode）是常規文件還是目錄？
使用 `S_ISDIR` macro 檢查 stat 結構中的模式位：
```cpp
struct stat s;
stat("/tmp", &s);
if (S_ISDIR(s.st_mode)) { ... 
```
注意，稍後我們將編寫健壯的代碼來驗證 stat 呼叫是否成功(返回 0);如果 `stat`調用失敗，我們應該假設stat 結構的內容是任意的。
## 如何遞歸到子目錄？
首先是一個謎題——你能在下面的代碼中找到多少錯誤？
```cpp
void dirlist(char *path) {
  
  struct dirent *dp;
  DIR *dirp = opendir(path);
  while ((dp = readdir(dirp)) != NULL) {
     char newpath[strlen(path) + strlen(dp->d_name) + 1];
     sprintf(newpath,"%s/%s", newpath, dp->d_name);
     printf("%s\n", dp->d_name);
     dirlist(newpath);
  }
}

int main(int argc, char **argv) { dirlist(argv[1]); return 0; }
```

你有找到 5 個問題嗎?

```cpp
// 檢查 opendir 結果（也許用戶給了我們一個不能作為目錄打開的路徑
if (!dirp) { perror("Could not open directory"); return; }
// +2 因為我們需要為 / 和終止 0 留出空間
char newpath[strlen(path) + strlen(dp->d_name) + 2]; 
// 正確的參數
sprintf(newpath,"%s/%s", path, dp->d_name); 
// 在遞歸之前執行統計測試（並驗證）
if (0 == stat(newpath,&s) && S_ISDIR(s.st_mode)) dirlist(newpath)
// 資源洩漏：while 迴圈後目錄文件句柄沒有關閉
closedir(dirp);
```

## 什麼是符號鏈接？它們是如何工作的？我怎麼做一個？

```cpp
symlink(const char *target, const char *symlink);
```
要在 shell 中創建符號鏈接，請使用 `ln -s `

要將鏈接的內容作為文件讀取，請使用 `readlink`

```
$ readlink myfile.txt
../../dir1/notes.txt
```
要讀取符號鏈接的元 (stat) 信息，請使用 `lstat `而不是`stat`

```cpp
struct stat s1, s2;
stat("myfile.txt", &s1); // 有關 notes.txt 文件的統計信息
lstat("myfile.txt", &s2); // 關於符號鏈接的統計信息
```

## 符號鏈接的優點

* 可以引用不存在的文件
* 不像硬鏈接，可以參考目錄和常規文件
* 可以引用存在於當前文件系統之外的文件(和目錄)

主要缺點:比普通文件和目錄慢。當鏈接內容被讀取時，它們必須被解釋為目標文件的新路徑。

## 什麼是 `/dev/null` 以及何時使用？
文件 `/dev/null` 是存儲您永遠不需要讀取的位的好地方！發送到 `/dev/null/` 的字節永遠不會被存儲 - 它們只是被丟棄。 `/dev/null` 的一個常見用途是丟棄標準輸出。例如，

```
$ ls . >/dev/null
```
## 為什麼我要設置目錄的粘性位？

當一個目錄的粘性位被設置時，只有文件的所有者、目錄的所有者和根用戶可以重命名(或刪除)這個文件。當多個用戶對一個公共目錄具有寫訪問權限時，這很有用。

粘性位的一個常見用途是用於共享和可寫的`/tmp`目錄。

## 為什麼 shell 和腳本程序以 `#!/usr/bin/env python` 開頭？

答:可移植性。雖然可以編寫到 python 或 perl 解釋器的完全限定路徑，但這種方法是不可移植的，因為您可能在不同的目錄中安裝了 python。

為了克服這個問題，使用`env`實用程序在用戶路徑上查找並執行程序。 env 實用程序本身歷史上一直存儲在`/usr/bin`中，並且必須使用絕對路徑指定它。

## 如何製作“隱藏”文件，即“ls”未列出？我如何列出它們？
簡單!創建以"."開頭的文件(或目錄)。 -那麼(默認情況下)它們不會被標準工具和實用程序顯示。

這通常用於將配置文件隱藏在用戶的主目錄中。例如，`ssh`將它的首選項存儲在一個名為`.sshd`的目錄中

要列出包括通常隱藏的條目在內的所有文件，請使用帶`-a`選項的`ls`

```
$ ls -a
.			a.c			myls
..			a.out			other.txt
.secret	
```

## 如果我關閉目錄上的執行位會發生什麼？
目錄的執行位用於控制目錄內容是否可列出。

```
$ chmod ugo-x dir1
$ ls -l
drw-r--r--   3 angrave  staff   102 Nov 10 11:22 dir1
```
然而，當試圖列出目錄的內容時，

```
$ ls dir1
ls: dir1: Permission denied
```
換句話說，目錄本身是可發現的，但其內容無法列出。

## 什麼是文件通配（誰做的）？
在執行程序之前，shell 將參數擴展為匹配的文件名。例如，如果當前目錄有三個以 my 開頭的文件名（my1.txt mytext.txt myomy），則
```
$ echo my*
```
擴展到
```
$ echo my1.txt mytext.txt myomy
```
這稱為文件通配，並在執行命令之前進行處理。即命令的參數與手動輸入每個匹配的文件名相同。

## 創建安全目錄
假設您在 /tmp 中創建了自己的目錄，然後設置了權限，以便只有您可以使用該目錄（見下文）。這安全嗎？
```
$ mkdir /tmp/mystuff
$ chmod 700 /tmp/mystuff
```
在創建目錄和更改目錄權限之間有一個機會窗口。這導致了一些基於競爭條件的漏洞(攻擊者在刪除特權之前以某種方式修改了目錄)。一些例子包括:

另一個用戶將`mystuff`替換為另一個用戶擁有的現有文件或目錄的硬鏈接，然後他們將能夠讀取和控制`mystuff`目錄的內容。哦，不——我們的秘密不再是秘密了!

然而，在這個特定的示例中，`/tmp`目錄設置了 sticky 位，因此其他用戶可能不會刪除`mystuff`目錄，所以上面描述的簡單攻擊場景是不可能的。這並不意味著創建目錄，然後將目錄設置為私有是安全的!更好的版本是用正確的權限自動創建目錄

```
$ mkdir -m 700 /tmp/mystuff
```

## 如何自動創建父目錄？
```
$ mkdir -p d1/d2/d3
```
如果 d1 和 d2 不存在，將自動創建它們

## 我預設的 umask 022;這是什麼意思？

umask從777中減去(減少)權限位，在open、mkdir等創建新文件和新目錄時使用。因此，`022`(八進制)意味著組和其他特權將不包括可寫位。每個進程(包括 shell)都有一個當前 umask 值。在進行 fork 時，子進程繼承父進程的 umask 值。

例如，通過在 shell 中將 umask 設置為 077，確保未來的文件和目錄創建將只對當前用戶進行訪問，

```
$ umask 077
$ mkdir secretdir
```
作為代碼範例，假設使用 `open()` 和模式位 `666`（用戶、組和其他的寫入和讀取位）創建了一個新文件：

```cpp
open("myfile", O_CREAT, S_IRUSR | S_IWUSR | S_IRGRP | S_IWGRP | S_IROTH | S_IWOTH);
```
如果 umask 是八進制 022，那麼創建的文件的權限將是 0666 & ~022 ie。

```
           S_IRUSR | S_IWUSR | S_IRGRP | S_IROTH
```
## 如何將字節從一個文件複製到另一個文件？

使用通用的 `dd`命令。例如，以下命令將 1 MB 的數據從文件 `/dev/urandom`複製到文件 `/dev/null`。數據被複製為 1024 個塊大小為 1024 字節的塊。

```
$ dd if=/dev/urandom of=/dev/null bs=1k count=1024
```
上面示例中的輸入和輸出文件都是虛擬的——它們不存在於磁盤上。這意味著傳輸速度不受硬件功率的影響。相反，它們是dev文件系統的一部分，`dev`文件系統是內核提供的虛擬文件系統。虛擬文件`/dev/urandom`提供了一個無限的隨機字節流，而虛擬文件`/dev/null`忽略寫入它的所有字節。 `/dev/null`的一個常見用法是丟棄命令的輸出，

```
$ myverboseexecutable > /dev/null
```
另一個常用的/dev虛擬文件是`/dev/zero`，它提供零字節的無限流。例如，在沒有任何磁盤 I/O 的情況下，將內核中的零字節流讀入進程內存並將字節寫回內核，我們可以對操作系統的性能進行基準測試。注意，吞吐量(~20 GB/s)很大程度上依賴於塊大小。對於小塊，額外的`read`和`write`系統調用的開銷將占主導地位。

```
$ dd if=/dev/zero of=/dev/null bs=1M count=1024
1024+0 records in
1024+0 records out
1073741824 bytes (1.1 GB) copied, 0.0539153 s, 19.9 GB/s
```
## 當我觸摸檔案時會發生什麼？
如果文件不存在，`touch`可執行文件會創建文件，並將文件的上次修改時間更新為當前時間。例如，我們可以使用當前時間創建一個新的私有文件：

```
$ umask 077       # 所有未來的新文件都將屏蔽所有 r、w、x 位以用於組和其他訪問
$ touch file123   # 如果文件不存在，則創建一個文件，並更新其修改時間
$ stat file123
  File: `file123'
  Size: 0         	Blocks: 0          IO Block: 65536  regular empty file
Device: 21h/33d	Inode: 226148      Links: 1
Access: (0600/-rw-------)  Uid: (395606/ angrave)   Gid: (61019/     ews)
Access: 2014-11-12 13:42:06.000000000 -0600
Modify: 2014-11-12 13:42:06.001787000 -0600
Change: 2014-11-12 13:42:06.001787000 -0600
```

一個使用touch的示例是強制 make 重新編譯一個文件，該文件在修改了 makefile 中的編譯器選項後沒有改變。記住 make 是'lazy' -它會比較源文件和相應的輸出文件的修改時間，看看文件是否需要重新編譯

```
$ touch myprogram.c   # 強制重新編譯我的來源檔案
$ make
```