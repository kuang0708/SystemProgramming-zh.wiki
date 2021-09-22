# C 動態記憶體分配
## 當我呼叫 malloc 時會發生什麼？
函數 `malloc `是一個 C library 呼叫，用於保留連續的內存塊。與堆棧內存不同，內存保持分配狀態，直到使用相同的指標呼叫 `free `為止。還有下面討論的 `calloc `和 `realloc`。
## malloc 會失敗嗎？
如果 `malloc `無法保留更多記憶體，則回傳 NULL。健壯的程序應該檢查回傳值。如果您的代碼假定 `malloc `成功而它沒有成功，那麼您的程序在嘗試寫入位址 0 時可能會崩潰（段錯誤）。
## Heap 在哪裡，有多大？
Heap 是進程記憶體的一部分，它沒有固定的大小。堆內存分配由 C library 在呼叫 `malloc`(`calloc`, `realloc`)和`free`時進行。
首先快速回顧一下進程記憶體:進程是程序正在運行的實例。每個進程都有自己的地址空間。例如，在一個 32 位的機器上，您的進程有大約 40 億個地址可以使用，但是不是所有的地址都是有效的，甚至不是映射到實際的物理內存(RAM)。在進程的內存中，你可以找到可執行代碼、 stack 空間、環境變量、全局(靜態)變量和 heap。

通過呼叫`sbrk`, C library 可以在程序需要更多堆記憶體時增加堆的大小。由於堆和堆棧(每個線程一個)需要增長，我們將它們放在地址空間的相對兩端。因此，對於典型的架構，堆將向上增長，而堆棧則向下增長。

事實:現代操作系統內存分配器不再需要`sbrk`—相反，它們可以請求虛擬內存的獨立區域，並維護多個內存區域。例如，與小的分配請求相比，千兆字節的請求可能被放置在不同的內存區域。然而，這個細節是一個不必要的複雜性:碎片和有效分配內存的問題仍然存在，因此我們將忽略實現的精確性，並將堆當作一個單獨的區域來編寫。
如果我們寫一個多線程程序(稍後會詳細介紹)，我們將需要多個堆棧(每個線程一個)，但只有一個堆。

在典型的體系結構中，堆是 `Data segment` 的一部分，在代碼和全局變量的上方開始。
## 程序是否需要調呼叫 brk 或 sbrk？
通常不會(儘管調用`sbrk(0)`可能很有趣，因為它告訴您當前堆的結束位置)。相反，程序使用的是C語言庫中的`malloc、calloc、realloc`和`free`。當需要額外的堆內存時，這些函數的內部實現將調用`sbrk`。
```cpp
void *top_of_heap = sbrk(0);
malloc(16384);
void *top_of_heap2 = sbrk(0);
printf("The top of heap went from %p to %p \n", top_of_heap, top_of_heap2);
```
範例輸出：`堆頂從 0x4000 到 0xa000`
## 什麼是calloc？
與 `malloc` 不同，`calloc `將內存內容初始化為零，並且還帶有兩個參數（項目的數量和每個項目的字節大小）。一個簡單但可讀的 `calloc `實現如下所示：
```cpp
void *calloc(size_t n, size_t size)
{
	size_t total = n * size; // 不檢查 overflow!
	void *result = malloc(total);
	
	if (!result) return NULL;
	
// 如果我們使用新的內存頁
// 剛剛通過呼叫 sbrk 從系統分配
// 那麼它們將為零，因此無需清零，

	memset(result, 0, total);
	return result; 
}
```
這些限制的進一步討論在[這裡](http://locklessinc.com/articles/calloc/)
程序員經常使用 `calloc `而不是在 `malloc `之後顯式呼叫 `memset`，將內存內容設置為零。注意 `calloc(x,y)` 與 `calloc(y,x) `相同，但您應該遵循手冊的公約。
```cpp
// 確保我們的記憶體初始化為零
link_t *link  = malloc(256);
memset(link, 0, 256); // 假設 malloc 返回了一個有效位址！!

link_t *link = calloc(1, 256); // 更安全: calloc(1, sizeof(link_t));
```
## 為什麼sbrk首先返回的內存初始化為零？
如果操作系統沒有將物理 RAM 的內容清零，則一個進程可能會了解以前使用過該內存的另一個進程的記憶體。這將是一個安全漏洞。
不幸的是，這意味著在釋放任何記憶體和簡單程序(最終使用系統新保留的內存)之前，`malloc`請求的記憶體通常為零。然後程序員錯誤地編寫了 C 程序，假定 malloc 的記憶體_永遠_為零。
```cpp
char* ptr = malloc(300);
// 內容可能為零，因為我們獲得了新的記憶體
// 所以初學者程序似乎可行!
// strcpy(ptr, "Some data"); // 處理數據
free(ptr);
// later
char *ptr2 = malloc(308); // 內容現在可能包含現有數據並且可能不為零
```
## 為什麼 malloc 不總是將內存初始化為零？
表現！我們希望 malloc 盡可能快。清零記憶體可能是不必要的。
## 什麼是 realloc 以及何時使用它？
`Realloc`允許您調整先前在堆上分配的現有記憶體分配(通過 malloc、calloc 或 Realloc )。 realloc 最常見的用途是調整用於保存陣列數值的記憶體大小。下面是一個簡單但可讀的 realloc 版本
```cpp
void * realloc(void * ptr, size_t newsize) {
  // 簡單的實現總是保留更多的記憶體
  // 並且沒有錯誤檢查
  void *result = malloc(newsize); 
  size_t oldsize =  ... //(取決於分配器的內部數據結構)
  if (ptr) memcpy(result, ptr, newsize < oldsize ? newsize : oldsize);
  free(ptr);
  return result;
}
```
realloc 的不正確使用如下所示：
```cpp
int *array = malloc(sizeof(int) * 2);
array[0] = 10; array[1] = 20;
// Ooops 需要用更大的陣列- 所以使用 realloc..
realloc (array, 3); // 錯誤!
array[2] = 30; 
```
上面的代碼包含兩個錯誤。首先，我們需要 3*sizeof(int) bytes 而不是 3 bytes。其次， realloc 可能需要將內存中的現有內容移動到新的位置。例如，可能沒有足夠的空間，因為已經分配了相鄰的字節。   realloc 的正確用法如下所示。
```cpp
array = realloc(array, 3 * sizeof(int));
// 如果陣列被複製到一個新位置，那麼舊的分配將被釋放。
```
健壯的版本還會檢查 `NULL `返回值。注意 `realloc `可用於增加和收縮分配。
## 我在哪裡可以知道更多？
請[參閱手冊](https://man7.org/linux/man-pages/man3/malloc.3.html)!
## 快速分配記憶體有多重要？
非常！分配和取消分配堆內存是大多數應用程序中的常見操作
# 分配介紹
## 什麼是最愚蠢的 malloc 和 free 實現，它有什麼問題？
```cpp
void* malloc(size_t size)
// 通過擴展堆空間向系統請求更多字節。 
// 失敗時 sbrk 回傳-1 
   void *p = sbrk(size); 
   if(p == (void *) -1) return NULL; // 沒有剩餘空間
   return p;
}
void free() {/* 不做任何事 */}
```
上述實現有兩個主要缺點：
* 系統調用呼叫(與 library 呼叫相比)。我們應該保留大量的記憶體，只是偶爾向系統請求更多記憶體。
* 不重用已釋放的記憶體。我們的程序從不重用堆記憶體——它只是不斷地請求一個更大的堆。
如果在典型程序中使用此分配器，該進程將很快耗盡所有可用記憶體。相反，我們需要一個可以有效使用堆空間並且僅在必要時請求更多記憶體的分配器。
## 什麼是放置策略？
在程序執行期間，記憶體被分配和回收(釋放)，因此堆記憶體中會有間隙(洞)，可以在將來的記憶體請求中重用。記憶體分配器需要跟踪堆的哪些部分當前被分配，哪些部分是可用的。

假設我們當前的堆大小是 64K，儘管不是所有的堆都在使用，因為程序已經釋放了一些之前的 malloc'd內存:
<table>
  <tr>
    <td>16KB 可使用</td>
    <td>10KB 已被分配</td>
    <td>1KB 可使用</td>
    <td>1KB 已被分配</td>
    <td>30KB 可使用</td>
    <td>4KB 已被分配</td>
    <td>**2KB here!**</td>
  </tr>
最差擬合策略找到足夠大的最大孔（因此將 30KB 孔分成兩個）：
<table>
  <tr>
    <td>16KB 可使用</td>
    <td>10KB 已被分配</td>
    <td>1KB 可使用</td>
    <td>1KB 已被分配</td>
    <td>**2KB here!**</td>
    <td>28KB 可使用</td>
    <td>4KB 已被分配!</td>
    <td>2KB 可使用</td>
  </tr>
第一個適合的策略找到第一個足夠大的可用孔（將 16KB 孔分成兩個）：
<table>
  <tr>
    <td>**2KB here!**</td>
    <td>14KB 可使用</td>
    <td>10KB 已被分配</td>
    <td>1KB 可使用</td>
    <td>1KB 已被分配</td>
    <td>30KB 可使用</td>
    <td>4KB 已被分配!</td>
    <td>2KB 可使用</td>
  </tr>
## 什麼是外部碎片化？
