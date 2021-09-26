## 建設中

## 請您解釋一下文件內容如何存儲在基於 i-node 的簡單文件系統中的簡單模型嗎？

當然!為了回答這個問題，我們將構建一個虛擬磁盤，然後編寫一些 C 代碼來訪問它的內容。我們的文件系統將可用的字節劃分為用於索引節點的空間和用於磁盤塊的更大的空間。每個磁盤塊將是 4096 字節-

```cpp
// 磁盤大小：
#define MAX_INODE (1024)
#define MAX_BLOCK (1024*1024)

// 每個塊是 4096 字節
typedef char[4096] block_t;

// 磁盤是一組 inode 和一組磁盤塊：
struct inode[MAX_INODE] inodes;
block[MAX_BLOCK] blocks;
```

注意，為了清晰起見，我們在這個代碼示例中不會使用'unsigned'。固定大小的節點將包含文件的字節大小、權限、用戶、組信息、時間元數據。與當前問題最相關的是，它還將包括 10 個指向磁盤塊的指針，我們將使用它們來引用實際文件的內容!

```cpp
struct inode {
    int[10] directblocks; // 塊數組的索引，即在哪裡可以找到文件的內容
    long size;
    // ... 標準 inode 元數據，例如
    int mode, userid, groupid;
    time_t ctime, atime, mtime;
}
```

現在我們可以弄清楚如何在文件的偏移`position`讀取一個字節：

```cpp
char readbyte(inode *inode, long position) {
    if (position < 0 || position >= inode->size) return -1; // 無效的偏移量

    int block_count = position / 4096, offset = position % 4096;
  
    // 塊數最好是 0..9 ！
    int physical_idx = lookup_physical_block_index(inode, block_count );

    // 健全性檢查磁盤塊索引是否合理...
    assert (physical_idx >= 0 && physical_idx < MAX_BLOCK);


    // 從我們的虛擬磁盤“塊”中讀取磁盤塊並返回特定字節
    return blocks[physical_idx][offset];
}
```

我們的 lookup_physical_block 的初始版本很簡單——我們可以使用我們的10 個直接塊表！

```cpp
int lookup_physical_block_index(inode *inode, int block_count) {
    assert (block_count >= 0 && block_count < 10);

    return inode->directblocks[block_count]; // 返回 [0,MAX_BLOCK) 之間的索引值[0,MAX_BLOCK)
}
```
這種簡單的表示是合理的，因為我們可以用 10 個塊(即 40KB)來表示所有可能的文件。那麼大文件呢?我們需要 inode 結構始終保持相同的大小，因此只要將現有的直接塊數組增加到 20，就會使 inode 的大小增加一倍。如果我們的大多數文件需要少於 10 個塊，那麼我們的 inode 存儲現在是非常浪費的。為了解決這個問題，我們將使用一個稱為間接塊的磁盤塊來擴展指針數組。我們只需要這個文件> 40KB

```cpp
struct inode {
    int[10] directblocks; // 如果 size<4KB 則只有第一個有效
    int indirectblock; // 大小 >= 40KB 時的有效值
    int size;
    ...
}
```

間接塊只是一個 4096 字節的常規磁盤塊，但我們將使用它來保存指向磁盤​​塊的指針。在這種情況下，我們的指針只是整數，因此我們需要將指針轉換為整數指針：

```cpp
int lookup_physical_block_index(inode *inode, int block_count) {
    assert (sizeof (int) == 4); // 警告此代碼假定索引為 4 個字節！
    assert (block_count >= 0 && block_count < 1024 + 10); // 0 <= block_count< 1034

    if (block_count < 10)
        return inode->directblocks[block_count];
  
    // 從磁盤讀取間接塊：
    block_t* oneblock = &blocks[inode->indirectblock];

    // 將 4KB 視為指向其他磁盤塊的 1024 個指針的數組
    int *table = (int *) oneblock;
  
    // 在表中查找正確的條目
    // 偏移 10 因為前 10 個數據塊已經
    // 佔
    return table[block_count - 10];
}
```

對於一個典型的文件系統，我們的索引值是 32 位元，即 4 字節。因此，在 4096 字節中，我們可以存儲4096 / 4 = 1024 個條目。這意味著我們的間接塊可以引用1024 * 4KB = 4MB的數據。通過前10個直接塊，我們可以容納高達 40KB + 1024 * 4KB= 4136KB 的文件。對於小於此值的文件，後面的一些表項可能是無效的。

對於更大的文件，我們可以使用兩個間接塊。然而，還有一個更好的選擇，它將允許我們有效地擴展到大型文件。我們將包含一個雙間接指針，如果這還不夠，還可以包含一個三重間接指針。雙間接指針意味著我們有一個包含 1024 項的磁盤塊表，這些磁盤塊用作 1024 項。這意味著我們可以引用 1024*1024 的磁盤數據塊。

![](https://camo.githubusercontent.com/804ce6dbdf6fa8fb8948ce90322d24be46882624f809b93365fb3e3b53d47992/687474703a2f2f7577373134646f632e73636f2e636f6d2f656e2f46535f61646d696e2f67726170686963732f7335636861696e2e676966)

（來源：[http://uw714doc.sco.com/en/FS_admin/graphics/s5chain.gif](http://uw714doc.sco.com/en/FS_admin/graphics/s5chain.gif)）

```cpp
int lookup_physical_block_index(inode *inode, int block_count) {
    if (block_count < 10)
        return inode->directblocks[block_count];

    // 對接下來的 1024 個塊使用間接塊：
    // 假設每個塊內可以容納 1024 個整數！
    if (block_count < 1024 + 10) {   
        int *table = (int *) &blocks[inode->indirectblock];
        return table[block_count - 10];
    }
    // 對於大文件，我們將使用表格表
    int i = (block_count - 1034) / 1024 , j = (block_count - 1034) % 1024;
    assert (i < 1024); // triple-indirect is not implemented here!

    int *table1 = (int *) &blocks[inode->doubleindirectblock];
    // 第一個表告訴我們在哪裡讀取第二個表......
    int *table2 = (int *) &blocks[table1[I]];
    return table2[j];
 
    // 對於巨大的文件，我們需要實現三重間接（表中表）
}
```
請注意，使用雙間接讀取一個字節需要 3 個磁盤塊讀取（兩個表和實際數據塊）。