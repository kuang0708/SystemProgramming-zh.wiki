# 再次提醒我權限是什麼意思？

每個文件和目錄都有一組 9 個權限位和一個類型字段

* r，讀取文件的權限 
* w，寫入文件的權限 
* x，執行文件的權限

chmod 777


|chmod | 7 |  7  |  7  |
|----|-----|-----|-----|
| 01 | 111 | 111 | 111 |
| d | rwx | rwx | rwx |
| 1 | 2   |  3  |  4  |


1.文件類型 

2.所有者權限

3.組權限 

4.其他人的許可

`mknod`更改第一個字段，即文件的類型。 `chmod`接受一個數字和一個文件並更改權限位。

該文件有一個所有者。如果您的進程具有與所有者(或根)相同的用戶 id，那麼第一個三元組中的權限將適用於您。如果您與文件屬於同一個組(所有文件也屬於一個組)，那麼下一組權限位將適用於您。如果以上都不適用，那麼最後一個三合會適用於你。

## 如何更改文件的權限？
使用`chmod`("change the file mode bits"的縮寫)

有一個系統調用，`int chmod(const char *path, mode_t mode);`但是我們將集中討論shell命令。使用`chmod`有兩種常見方法;使用八進制值或符號字符:

```
$ chmod 644 file1
$ chmod 755 file2
$ chmod 700 file3
$ chmod ugo-w file4
$ chmod o-rx file4
```
以 8 為基數(八進制)的數字描述了每個角色的權限:擁有文件的用戶、組和其他所有人。八進制數是三種權限的三個值的和:read(4)，write(2)，execute(1)

例如:chmod 755 myfile

* r + w + x = digit
* 用戶具有 4+2+1，完全權限
* 組具有 4+0+1，讀和執行權限
* 所有用戶具有 4+0+1的讀、執行權限

## 如何從 ls 讀取權限字符？

使用' ls - l '。注意，權限將以'drwxrwxrwx'的格式輸出。第一個字符表示文件類型。第一個字符的可能值:

* (-)常規文件
* (d)目錄
* (c)字符設備文件
* (左)符號鏈接
* (p)pipe
* (b)塊設備
* (s)套接字

## 甚麼是 sudo?
使用 `sudo`成為機器上的管理員。例如:通常情況下(除非在'/etc/fstab'文件中明確指定，否則您需要根權限來掛載文件系統)。 `Sudo`可用於臨時以 root 身份運行命令(如果用戶具有 Sudo 權限)

```
$ sudo mount /dev/sda2 /stuff/mydisk
$ sudo adduser fred
```
## 如何更改文件的所有權？

使用 `chown username filename`

## 如何從代碼設置權限？
`chmod(const char *path, mode_t mode);`

## 為什麼有些文件是“setuid”？這是什麼意思？

The set-user-ID-on-execution位在文件運行時更改與進程關聯的用戶。這通常用於需要以根用戶身份運行但由非根用戶執行的命令。這方面的一個例子是 `sudo`

The set-group-ID-on-execution命令用於修改進程所在的組。

## 它們為什麼有用？
最常見的用例是用戶可以在程序運行期間擁有 root(admin) 訪問權限。

## Sudo 以什麼權限運行？
```
$ ls -l /usr/bin/sudo
-r-s--x--x  1 root  wheel  327920 Oct 24 09:04 /usr/bin/sudo
```
's' 位表示執行和設置 uid；進程的有效用戶 ID 將與父進程不同。在這個例子中，它將是 root

## getuid() 和 geteuid() 有什麼區別？
* `getuid `返回真實用戶 ID（如果以 root 身份登錄則為零） 
* `geteuid `返回有效的用戶 ID（如果作為 root，則為零，例如由於在程序上設置了 setuid 標誌）

## 如何確保只有特權用戶才能運行我的代碼？
通過調用 `geteuid()` 來檢查用戶的有效權限。返回值為零意味著程序以 root 身份有效運行。