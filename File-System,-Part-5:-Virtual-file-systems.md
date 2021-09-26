## 虛擬檔案系統
POSIX 系統，比如 Linux 和 Mac OSX (基於 BSD )，包括幾個虛擬檔案系統，它們作為檔案系統的一部分被掛載(可用)。這些虛擬檔案系統中的檔案在磁盤上不存在;它們是由內核在進程請求目錄列表時動態生成的。 Linux 提供了 3 個主要的虛擬檔案系統

```
/dev  -物理和虛擬設備列表（例如網卡、cdrom、隨機數生成器）
/proc - 每個進程使用的資源列表和（按照傳統）系統信息集
/sys - 內部內核實體的有組織的列表
```
例如，如果我想要連續的 stream  0s，我可以 `cat /dev/zero`。

## 如何找出當前可用（已安裝）的檔案系統？
使用 mount 使用沒有任何選項的 mount 會生成一個已安裝檔案系統的列表（每行一個檔案系統），包括網絡、虛擬和本地（旋轉磁盤/基於 SSD）的檔案系統。這是 mount 的典型輸出

```
$ mount
/dev/mapper/cs241--server_sys-root on / type ext4 (rw)
proc on /proc type proc (rw)
sysfs on /sys type sysfs (rw)
devpts on /dev/pts type devpts (rw,gid=5,mode=620)
tmpfs on /dev/shm type tmpfs (rw,rootcontext="system_u:object_r:tmpfs_t:s0")
/dev/sda1 on /boot type ext3 (rw)
/dev/mapper/cs241--server_sys-srv on /srv type ext4 (rw)
/dev/mapper/cs241--server_sys-tmp on /tmp type ext4 (rw)
/dev/mapper/cs241--server_sys-var on /var type ext4 (rw)rw,bind)
/srv/software/Mathematica-8.0 on /software/Mathematica-8.0 type none (rw,bind)
engr-ews-homes.engr.illinois.edu:/fs1-homes/angrave/linux on /home/angrave type nfs (rw,soft,intr,tcp,noacl,acregmin=30,vers=3,sec=sys,sloppy,addr=128.174.252.102)
```
請注意，每一行都包含檔案系統的檔案系統類型源和掛載點。為了減少這個輸出，我們可以將它輸送到 `grep `中，並且只看到與正則表達式匹配的行。

```
>mount | grep proc  # only see lines that contain 'proc'
proc on /proc type proc (rw)
none on /proc/sys/fs/binfmt_misc type binfmt_misc (rw)
```

## random 和 urandom 之間的區別？

/dev/random 是一個包含數字生成器的檔案，其中的 entropy 是由環境噪聲決定的。隨機將阻塞/等待，直到從環境中收集到足夠的 entropy 。

/dev/urandom 類似於 random，但不同的是它允許重複(更低的 entropy threshold)，因此不會阻塞。

## 其他檔案系統

```
$ cat /proc/sys/kernel/random/entropy_avail
$ hexdump /dev/random
$ hexdump /dev/urandom

$ cat /proc/meminfo
$ cat /proc/cpuinfo
$ cat /proc/cpuinfo | grep bogomips

$ cat /proc/meminfo | grep Swap

$ cd /proc/self
$ echo $$; cd /proc/12345; cat maps
```
## 掛載檔案系統
假設我有一個檔案系統掛在 `/dev/cdrom` 上，我想從中讀取。我必須先將它堆​​到一個目錄中，然後才能進行任何操作。
```
$ sudo mount /dev/cdrom /media/cdrom
$ mount
$ mount | grep proc
```
## 如何掛載磁盤映像？
假設您已經下載了一個可引導的 linux 磁盤映像...
```
wget http://cosmos.cites.illinois.edu/pub/archlinux/iso/2015.04.01/archlinux-2015.04.01-dual.iso
```
在將檔案系統放在 CD 上之前，我們可以將檔案掛載為檔案系統並瀏覽其內容。注意，mount 需要 root 訪問權限，所以讓我們使用 sudo 運行它

```
$ mkdir arch
$ sudo mount -o loop archlinux-2015.04.01-dual.iso ./arch
$ cd arch
```

在使用 mount 命令之前，arch 目錄是新的，顯然是空的。安裝後，`arch/`的內容將從`archlinux-2014.11.01-dual.iso`檔案系統中存儲的檔案和目錄中提取。 `loop`選項是必需的，因為我們想掛載一個普通檔案，而不是一個塊設備(如物理磁盤)。

loop 選項將原始檔案包裝為塊設備——在本例中，我們將在下面的示例中發現檔案系統是在`/dev/loop0`下提供的:我們將輸出管道輸送到`grep`中，這樣我們就只能看到包含'arch'的相關輸出行。

```
$ mount | grep arch
/home/demo/archlinux-2014.11.01-dual.iso on /home/demo/arch type iso9660 (rw,loop=/dev/loop0)
```
iso9660 檔案系統是一個只讀檔案系統，最初是為光存儲介質（即 CDroms）設計的。嘗試更改檔案系統的內容將失敗

```
$ touch arch/nocando
touch: cannot touch `/home/demo/arch/nocando': Read-only file system
```