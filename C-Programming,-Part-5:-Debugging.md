# The Hitchhiker's Guide to Debugging C Programs
這將是幫助您調試C語言的大量指南。有不同的級別可以檢查錯誤，我們會介紹其中的大部分。您可以隨意添加任何對調試C語言有幫助的內容，包括但不限於調試器的使用、識別常見錯誤類型、陷阱和有效的谷歌提示。
## In-Code Debugging
###  乾淨的程式碼
使用輔助函數使代碼模塊化。如果有一個重複的任務(例如，在malloc MP中獲取指向連續塊的指針)，將它們設置為輔助函數。確保每個函數都能很好地完成一件事，這樣就不必調試兩次。

假設我們在做選擇排序通過在每次迭代中找到最小的元素，所以

    void selection_sort(int *a, long len){
         for(long i = len-1; i > 0; --i){
             long max_index = i;
             for(long j = len-1; j >= 0; --j){
                 if(a[max_index] < a[j]){
                      max_index = j;
                 }
             }
             int temp = a[i];
             a[i] = a[max_index];
             a[max_index] = temp;
         }

    }

很多人都可以看到代碼中的bug，但是可以幫助將上面的方法重構為

    long max_index(int *a, long start, long end);
    void swap(int *a, long idx1, long idx2);
    void selection_sort(int *a, long len);

誤差只存在於一個函數中。

最後，我們不是一個關於重構/調試代碼的類。事實上，大多數係統代碼都非常糟糕，以至於您不想去閱讀它。但是為了調試，從長遠來看，採用一些實踐可能會對您有好處。

### 維護!
使用斷言來確保您的代碼運行到某一點——更重要的是，確保您以後不會破壞它。例如，如果你的數據結構是一個雙鍊錶，你可以做一些像`assert(node->size == node->next->prev->size)`這樣的操作來斷言下一個節點有一個指向當前節點的指針。你也可以檢查指針是否指向一個預期範圍的內存地址，不是空的，->大小是合理的等等。 NDEBUG宏將禁用所有斷言，所以在完成調試後不要忘記設置它。
[http://www.cplusplus.com/reference/cassert/assert/]
(http://www.cplusplus.com/reference/cassert/assert/)
下面是一個使用assert的簡單例子。假設我用memcpy寫代碼

    assert(!(src < dest+n && dest < src+n)); //Checks overlap
    memcpy(dest, src, n);

這種檢查可以在編譯時關閉，但將為您節省大量調試的麻煩!
### printfs
當所有這些都失敗時，瘋狂地打印!你的每個函數都應該知道它要做什麼(即find_min最好找到最小元素)。您希望測試您的每個函數都在執行它設定的任務，並確切地看到代碼在哪裡出錯。在競爭條件的情況下，tsan可能會有所幫助，但是讓每個線程在特定時間打印數據可以幫助您識別競爭條件。
## Valgrind
Valgrind是一套工具，旨在提供調試和分析工具，使您的程序更正確，並檢測一些運行時問題。這些工具中最常用的是Memcheck，它可以檢測許多與內存相關的錯誤，這些錯誤在C和c++程序中很常見，可能導致崩潰和不可預知的行為(例如，未釋放的內存緩衝區)。
要在你的程式中運行Valgrind:
    
    valgrind --leak-check=yes myprogram arg1 arg2

或
 
    valgrind ./myprogram

參數是可選的，運行的默認工具是Memcheck。輸出將以分配數量、釋放的分配數量和錯誤數量的形式顯示。

範例

![](https://camo.githubusercontent.com/20b1b7c54ea4a1146d81db2f748a59d45d4f2e3d0576bb8f0715f55f513b2bdd/68747470733a2f2f692e696d6775722e636f6d2f5a6442574476682e706e67)

這裡有一個例子可以幫助您解釋上述結果。假設我們有一個像這樣的簡單程式:

      #include <stdlib.h>

        void dummy_function()
        {
          int* x = malloc(10 * sizeof(int));
           x[10] = 0;        // 錯誤1:正如你在這裡看到的，我們寫入一個界外記憶體位址
        }                    // 錯誤2:記憶體洩漏，沒有釋放分配的x
        int main(void)
        {
           dummy_function();
           return 0;
        }

讓我們看看Valgrind將輸出什麼(這個程序編譯和運行時沒有錯誤)。

    ==29515== Memcheck, a memory error detector
    ==29515== Copyright (C) 2002-2015, and GNU GPL'd, by Julian Seward et al.
    ==29515== Using Valgrind-3.11.0 and LibVEX; rerun with -h for copyright info
    ==29515== Command: ./a
    ==29515== 
    ==29515== Invalid write of size 4
    ==29515==    at 0x400544: dummy_function (in /home/rafi/projects/exocpp/a)
    ==29515==    by 0x40055A: main (in /home/rafi/projects/exocpp/a)
    ==29515==  Address 0x5203068 is 0 bytes after a block of size 40 alloc'd
    ==29515==    at 0x4C2DB8F: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-                linux.so)
    ==29515==    by 0x400537: dummy_function (in /home/rafi/projects/exocpp/a)
    ==29515==    by 0x40055A: main (in /home/rafi/projects/exocpp/a)
    ==29515== 
    ==29515== 
    ==29515== HEAP SUMMARY:
    ==29515==     in use at exit: 40 bytes in 1 blocks
    ==29515==   total heap usage: 1 allocs, 0 frees, 40 bytes allocated
    ==29515== 
    ==29515== LEAK SUMMARY:
    ==29515==    definitely lost: 40 bytes in 1 blocks
    ==29515==    indirectly lost: 0 bytes in 0 blocks
    ==29515==      possibly lost: 0 bytes in 0 blocks
    ==29515==    still reachable: 0 bytes in 0 blocks
    ==29515==         suppressed: 0 bytes in 0 blocks
    ==29515== Rerun with --leak-check=full to see details of leaked memory
    ==29515== 
    ==29515== For counts of detected and suppressed errors, rerun with: -v
    ==29515== ERROR SUMMARY: 1 errors from 1 contexts (suppressed: 0 from 0)

**無效寫入**:它檢測到我們的堆塊溢出(在已分配的塊之外寫入)
**絕對丟失**:記憶體洩漏——您可能忘記釋放記憶體塊了
Valgrind是一個非常有效的在運行時檢查錯誤的工具。在這種行為方面，C語言是非常特殊的，所以在編譯完程序後，您可以使用Valgrind來修復編譯器可能無法捕獲的錯誤，這些錯誤通常發生在程序運行時。

更多信息可以參考[官網](http://valgrind.org/docs/manual/quick-start.html)。
## Tsan
ThreadSanitizer是谷歌的一個工具，內置在clang(和gcc)中，用於幫助您檢測代碼中的競爭條件。有關該工具的更多信息，請參見Github wiki。

注意，使用tsan運行會降低代碼的速度。

    #include <pthread.h>
    #include <stdio.h>

    int Global;

    void *Thread1(void *x) {
        Global++;
        return NULL;
    }

    int main() {
        pthread_t t[2];
        pthread_create(&t[0], NULL, Thread1, NULL);
        Global = 100;
        pthread_join(t[0], NULL);
    }
    // 使用gcc -fsanitize=thread -pie -fPIC -ltsan -g simple_race.c編譯

我們可以看到，在Global變量上有一個競爭條件。主線程和用pthread_create創建的線程都會同時嘗試更改這個值。但是，ThreadSanitizer能抓得到嗎?

    $ ./a.out
    ==================
    WARNING: ThreadSanitizer: data race (pid=28888)
      Read of size 4 at 0x7f73ed91c078 by thread T1:
        #0 Thread1 /home/zmick2/simple_race.c:7 (exe+0x000000000a50)
        #1  :0 (libtsan.so.0+0x00000001b459)

      Previous write of size 4 at 0x7f73ed91c078 by main thread:
        #0 main /home/zmick2/simple_race.c:14 (exe+0x000000000ac8)

      Thread T1 (tid=28889, running) created by main thread at:
        #0  :0 (libtsan.so.0+0x00000001f6ab)
        #1 main /home/zmick2/simple_race.c:13 (exe+0x000000000ab8)

    SUMMARY: ThreadSanitizer: data race /home/zmick2/simple_race.c:7 Thread1
    ==================
    ThreadSanitizer: reported 1 warnings

如果我們用調試標誌編譯，那麼它也會給我們變量名。
## GDB
介紹:[http://www.cs.cmu.edu/~gilpin/tutorial/](http://www.cs.cmu.edu/~gilpin/tutorial/)

**以編程方式設置斷點**
在用GDB調試複雜的C程序時，一個非常有用的技巧是在源代碼中設置斷點

    int main() {
        int val = 1;
        val = 42;
        asm("int $3"); // 在這裡設置斷點
        val = 7;
    }

    
    $ gcc main.c -g -o main && ./main
    (gdb) r
    [...]
    Program received signal SIGTRAP, Trace/breakpoint trap.
    main () at main.c:6
    6	    val = 7;
    (gdb) p val
    $1 = 42

**檢查記憶體內容**
[[http://www.delorie.com/gnu/docs/gdb/gdb_56.html]](http://www.delorie.com/gnu/docs/gdb/gdb_56.html)


舉例來說

    int main() {
        char bad_string[3] = {'C', 'a', 't'};
        printf("%s", bad_string);
    }

    $ gcc main.c -g -o main && ./main
    $ Cat ZVQ�� $

    (gdb) l
    1	#include <stdio.h>
    2	int main() {
    3	    char bad_string[3] = {'C', 'a', 't'};
    4	    printf("%s", bad_string);
    5	}
    (gdb) b 4
    Breakpoint 1 at 0x100000f57: file main.c, line 4.
    (gdb) r
    [...]
    Breakpoint 1, main () at main.c:4
    4	    printf("%s", bad_string);
    (gdb) x/16xb bad_string
    0x7fff5fbff9cd:	0x63	0x61	0x74	0xe0	0xf9	0xbf	0x5f	0xff
    0x7fff5fbff9d5:	0x7f	0x00	0x00	0xfd	0xb5	0x23	0x89	0xff

    (gdb)

這裡，通過使用參數為`16xb`的`x`命令，我們可以看到，從內存地址`0x7fff5fbff9c `(bad_string的值)開始，printf實際上將下列字節序列視為字符串，因為我們提供了一個沒有空結束符的格式錯誤的字符串。

`0x63 0x61 0x74 0xe0 0xf9 0xbf 0x5f 0xff 0x7f 0x00`