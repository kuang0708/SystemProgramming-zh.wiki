>問題編號可能會更改

## Q1
編寫一個函數，使用 fseek 和 ftell 將文件的中間字符替換為“X”

```cpp
void xout(char* filename) {
  FILE *f = fopen(filename, ____ );
  


}
```
## Q2
在`ext2`文件系統中，為了訪問文件`/dir1/subdirA/notes.txt`的第一個字節，需要從磁盤讀取多少索引節點?假設根目錄中的目錄名和 inode 號碼(而不是 inode 本身)已經在內存中。

## Q3
在`ext2`文件系統中，要訪問文件`/dir1/subdirA/notes.txt`的第一個字節，必須從磁盤讀取的最小磁盤塊數是多少?假設根目錄中的目錄名和 inode 號以及所有 inode 都已經在內存中。

## Q4
在具有 32 位元位址和 4KB 磁盤塊的 `ext2`文件系統中，一個可以存儲 10 個直接磁盤塊號的 inode。需要單個間接表所需的最小文件大小是多少？ ii) 雙向表？

## Q5
修復下面的 shell 命令 `chmod`來設置文件 `secret.txt` 的權限，以便所有者可以讀取、寫入和執行該組可以讀取的權限，而其他所有人都沒有訪問權限。

```
chmod 000 secret.txt
```
