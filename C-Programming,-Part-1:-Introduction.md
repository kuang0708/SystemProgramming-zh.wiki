## 想要快速了解 C 嗎?
* 繼續閱讀下面的 C 編程速成課程
* 然後看 [C Gotchas wiki page.](https://github.com/angrave/SystemProgramming/wiki/C-Programming%2C-Part-3%3A-Common-Gotchas)
* 再學習 [text I/O](https://github.com/angrave/SystemProgramming/wiki/C-Programming%2C-Part-2%3A-Text-Input-And-Output)
* 在 [Lawrence's intro videos](http://cs-education.github.io/sys/#/lessons) 中放鬆一下吧 (你也可以用瀏覽器中的虛擬機來玩!)
## 外部資源
* [Learn X in Y](https://learnxinyminutes.com/docs/c/) (強力推薦!)
* [C for C++/Java Programmers](https://course.ccs.neu.edu/com3620/parent/C-for-Java-C++/c-for-c++-alt.html)
* [C Tutorial by Brian Kernighan](http://www.lysator.liu.se/c/bwk-tutor.html)
* [c faq](http://c-faq.com/)
* [C Bootcamp](https://gribblelab.org/CBootCamp/index.html)
* [C/C++ function reference](http://www.cplusplus.com/reference/clibrary/)
* [gdb (Gnu debugger) tutorial ](http://www.unknownroad.com/rtfm/gdbtut/gdbtoc.html)提示:使用"-tui"命令行參數運行gdb，以獲得調試器的全屏版本。

## C 的課程介紹
請為我修正打字錯誤和格式錯誤，並添加有用的鏈接
## 如何用 C 語言編寫一個完整的 hello world 程式?

    #include <stdio.h>
    int main(void) { 
        printf("Hello World\n");
        return 0; 
    }
## 為什麼我們使用 `#include <stdio.h>`?
人性是懶惰的!我們不想宣告 `printf` 函數。幸好，它已經在 `stdio.h` 中為我們完成了。`#include` 包含文件的內容，作為要編譯的文件的一部分。

具體來說，`#include` 接受位於作業系統某處的文件 `stdio.h` (代表標準輸入 `stdin` 和輸出 `stdio`)，複製其內容，並將其替換為 `#include` 所在的位置。
### C 語言的字串是如何表示的?
它們在記憶體中被表示為字元。字串的末尾包含一個 NULL(0) 字節。所以 `ABC` 需要 4 個字節 `[A, B, C, '\0']`。找出 C 字符串長度的唯一方法是持續讀取記憶體，直到找到 NULL 字節。

當您在表達式中宣告字串值為 `ABC` 時，字串值的型別會是 char 指標 (`char*`)，它指向字串的第一個字元。這意味著下面範例中的 ptr 將存放字串中第一個字元的記憶體位址。
    
    char *ptr = "ABC"
初始化字符串的一些常見方法包括:
   
    char *str = "ABC";
    char str[] = "ABC";
    char str[]={'A','B','C','\0'};

## 你要如何宣告指標?
指標指向一個記憶體位址。指標的類型很有用——它告訴編譯器需要讀/寫多少字節。你可以如下聲明一個指標。

    int *ptr1;
    char *ptr2;
由於C語言的語法，`int*`或任何指標實際上不是它自己的類型。必須在每個指標變量前面加上星號。一個常見的問題是

    int* ptr3, ptr4;
將只聲明 `*ptr3` 為指標。`ptr4` 實際上是一個普通的 int 變量。要修復這個聲明，請將 `*` 放在指標前面

    int *ptr3, *ptr4;
## 如何使用指標讀/寫一些記憶體?
假設我們聲明了一個指標 `int *ptr`。為了便於討論，我們假設 ptr 指向記憶體位址 `0x1000`。如果要寫入指標，可以 **[dereference](https://en.wikipedia.org/wiki/Dereference_operator)** 並賦值 `*ptr`。

    *ptr = 0; // 寫入一些記憶體
C 將做的是接受指標的類型，它是一個 `int` 類型，並從指標的開始寫入 `sizeof(int)` 個字元，這意味著字元 `0x1000`,  `0x1001`, `0x1002`, `0x1003` 將全部為零。寫入的字元數取決於指標類型。它對所有的基本類型都是一樣的，但結構有一點不同。
## 什麼是指標運算?
你可以將整數加到指標上。但是，指標類型用於確定指標的增量大小。對於char指標，這很簡單，因為字符總是一個字節:

    char *ptr = "Hello"; // ptr保存'H'的記憶體位置
    ptr += 2; //ptr現在指向第一個'1'
如果一個int類型是4字節，那麼ptr+1指向ptr所指向的4字節之後。

    char *ptr = "ABCDEFGH";
    int *bna = (int *) ptr;
    bna +=1; // Would cause iterate by one integer space (i.e 4 bytes on some systems)
    ptr = (char *) bna;
    printf("%s", ptr);
    /* 注意如何只打印‘EFGH’。這是為什麼呢?正如上面提到的，當表演的時候
    'bna+=1'我們將**integer**指標增加1，(在大多數係統上轉換為4字節)
    相當於4個字符(每個字符僅為1字節)*/
    return 0;

因為C語言中的指標運算總是自動按所指向類型的大小進行縮放，所以不能對空指標執行指標運算。

你可以把C語言中的指標運算看作是這樣做的

如果我想做的話

    int *ptr1 = ...;
    int *offset = ptr1 + 4;
認為

    int *ptr1 = ...;
    char *temp_ptr1 = (char*) ptr1;
    int *offset = (int*)(temp_ptr1 + sizeof(int)*4);
來獲取值。**每次你做指標運算的時候，深呼吸，確保你正在移動的字節數是你認為你正在移動的。**
## 什麼是無效指標?
沒有類型的指標(非常類似於void變量)。當你正在處理未知的數據類型或在C程式與其他編程語言之間進行交互時，會使用無效指標。你可以把它看作一個原始指標，或者只是一個記憶體位址。因為void類型沒有大小，所以不能直接對其進行讀寫。例如

    void *give_me_space = malloc(10);
    char *string = give_me_space;
這並不需要強制類型轉換，因為C會自動將`void*`提升為合適的類型。注意:

gcc 和 clang 並不完全符合 ISO-C 標準，這意味著它們將允許您在無效指標上進行算術運算。他們會把它當作一個 char 指標，但不會這樣做，因為它可能不適用於所有的編譯器!
## `printf` 呼叫寫入還是寫入呼叫 `printf`?
`printf` 呼叫 `write`。 `printf` 包含一個內部緩衝區，因此，為了提高性能，`printf` 不能在每次呼叫 `printf` 時都呼叫 `write`。`printf` 是一個 C 函式庫中的函式。 `write` 是一個系統呼叫，正如我們所知，系統呼叫的成本是昂貴的。另一方面，`printf` 使用的緩衝區在這一點上更適合我們的需要
## 如何輸出指標值?整數?字符串?
對指使用格式說明符“%p”，對整數使用格式說明符“%d”，對字符串使用格式說明符“%s”。可以在[這裡](http://www.cplusplus.com/reference/cstdio/printf/)找到所有格式說明符的完整列表

整數的例子:

    int num1 = 10;
    printf("%d", num1); //prints num1

整數指標的例子:

    int *ptr = (int *) malloc(sizeof(int));
    *ptr = 10;
    printf("%p\n", ptr); //顯示指標所指向的位址
    printf("%p\n", &ptr); /*顯示指標位址 -- 當處理指標時是非常有用的*/
    printf("%d", *ptr); //顯示ptr的整數內容
    return 0;

字串的例子:

    char *str = (char *) malloc(256 * sizeof(char));
    strcpy(str, "Hello there!");
    printf("%p\n", str); // 顯示 heao 的位址
    printf("%s", str);
    return 0;
[Strings as Pointers & Arrays @ BU](https://www.cs.bu.edu/teaching/c/string/intro/)
## 如何標準的將輸出保存到檔案中?
最簡單的方法: 運行您的程式並使用 shell 進行 redirection，例如:

    ./program > output.txt

    #To read the contents of the file,
    cat output.txt

更複雜的方法: close(1)，然後使用 open 重新打開 file descriptor。看到 [http://cs-education.github.io/sys/#chapter/0/section/3/activity/0](http://cs-education.github.io/sys/#chapter/0/section/3/activity/0)
[Strings as Pointers & Arrays @ BU](https://www.cs.bu.edu/teaching/c/string/intro/)
## 指標和陣列有什麼區別?舉例說明某件事你可以用其中一件而不能用另一件。

    char ary[] = "Hello";
    char *ptr = "Hello";

舉例

陣列名稱指向數組的第一個字節。 `ary` 和 `ptr` 都可以打印出來:

    char ary[] = "Hello";
    char *ptr = "Hello";
    // 顯示出位址和内容
    printf("%p : %s\n", ary, ary);
    printf("%p : %s\n", ptr, ptr);

陣列是可變的，所以我們可以改變它的內容(注意不要寫超出數組末尾的字節)。幸運的是，“世界”並不比“你好”長

在本例中，char 指標 `ptr` 指向一些只讀記憶體(靜態分配的字符串字面值存儲在其中)，因此不能更改這些內容。

    strcpy(ary, "World"); // 可以
    strcpy(ptr, "World"); // 無法- 分割錯誤(崩潰)

但是，與陣列不同的是，我們可以將 `ptr` 改為指向另一塊記憶體，

    ptr = "World"; // 可以!
    ptr = ary; // 可以!
    ary = (..anything..) ; //不會編譯
    // ary注定總是引用原始陣列。
    printf("%p : %s\n", ptr, ptr);
    strcpy(ptr, "World"); // 可以因為現在ptr指向可變記憶體(陣列)

從這裡可以得到的是指標*可以指向任何類型的記憶體，而C陣列[]只能指向heap上的記憶體。在更常見的情況下，指標將指向堆記憶體，在這種情況下，指標引用的記憶體可以修改。
##` Sizeof()`返回字節數。那麼使用上面的程式，sizeof(ary)和sizeof(ptr)是什麼?
`sizeof (ary)`: `ary`是一個陣列。返回整個數組所需的字節數(5個字符+ 0字節= 6個字節)`sizeof(ptr)`:與sizeof(char *)相同。返回指標所需的字節數(例如32位或64位機器為4或8)
`Sizeof`是一個特殊的操作符。實際上，它是編譯器在編譯程序之前替換的東西，因為所有類型的大小在編譯時就知道了。當你有`sizeof(char*)`，它接受你機器上指標的大小(64位機器是8個字節，32位機器是4個字節，以此類推)。當您嘗試`sizeof(char[])`時，編譯器會查看它並替換整個數組所包含的字節數，因為數組的總大小在編譯時就已經知道了。

    char str1[] = "will be 11";
    char* str2 = "will be 8";
    sizeof(str1) //是11，因為它是陣列
    sizeof(str2) //是8，因為它是指標.

注意，使用sizeof来表示字符串的長度!
## 以下哪個程式是錯誤的或正確的，為什麼?

    int* f1(int *p) {
        *p = 42;
        return p;
    } // 這個程式是正確的;

    char* f2() {
        char p[] = "Hello";
        return p;
    } // 這個代碼是錯誤的!

解釋:heap上創建了一個數組p，它的大小是正確的，可以容納H,e,l,l,o和一個空字節，即(6)字節。該陣列存儲在heap上，從f2返回後無效。

    char* f3() {
        char *p = "Hello";
        return p;
    } // 可以

說明:p是一個指標。它保存了字符串常量的地址。即使在f3返回後，該字符串常量仍然有效。

    char* f4() {
        static char p[] = "Hello";
        return p;
    } // 可以

說明:陣列是靜態的，這意味著它在進程的生命週期記憶體在(靜態變量不在堆或heap上)。
## 如何查詢C資料庫的呼叫和系統呼叫?
使用手冊頁。注意，手冊頁是按章節組織的。第2節=系統呼叫。第3節= C資料庫。 Web:谷歌“man7 open”shell: man -S2 open或man -S3 printf
## 如何在heap上分配記憶體?
使用malloc。還有realloc和calloc。通常與sizeof連用。例如，足夠的空間容納10個整數

    int *space = malloc(sizeof(int) * 10);

## 這個字符串複製程式有什麼問題?

    void mystrcpy(char*dest, char* src) { 
      // void 表示沒有回傳值   
      while( *src ) { dest = src; src ++; dest++; }  
    }

在上面的程式中，它只是將dest指標改為指向源字符串。另外，null字節也不會被複製。這裡有一個更好的版本

      while( *src ) { *dest = *src; src ++; dest++; } 
      *dest = *src;

注意，通常還會看到以下類型的實現，它在表達式測試中執行所有操作，包括複製null字節。

      while( (*dest++ = *src++ )) {};

## 如何寫一個strdup替換?

    // 使用strlen+1查找0字元…
    char* mystrdup(char*source) {
       char *p = (char *) malloc ( strlen(source)+1 );
       strcpy(p,source);
       return p;
    }

## 如何不分配heap中的記憶體?
 使用 free!

    int *n = (int *) malloc(sizeof(int));
    *n = 10;
    //寫一點東西
    free(n);

## 什麼是double free error?你怎麼能避免呢?什麼是懸浮指標?你如何避免呢?
雙自由錯誤是當您意外地試圖釋放相同的分配兩次。

    int *p = malloc(sizeof(int));
    free(p);

    *p = 123; // 喔不! - 懸空指標!向我們不再擁有的記憶體寫入
    free(p); // 喔不! - Double free!

解決的辦法首先是編寫正確的程式!其次，一旦記憶體被釋放，就重置指標是很好的編程衛生。這確保指標不會被錯誤地使用而不會導致程式崩潰。

解決辦法:

    p = NULL; // 現在你不能錯誤地使用這個指標

## 緩衝區溢出的一個例子是什麼?
著名的例子:Heart Bleed(對大小不足的緩衝區執行memcpy)。簡單的例子:在確定所需記憶體的大小時，實現一個strcpy，而忘記給strlen加1。
## 什麼是typedef，你如何使用它?
聲明類型的別名。通常與struct一起使用，以減少必須將'struct'作為類型的一部分而造成的視覺混亂。

    typedef float real; 
    real gravity = 10;
    // typedef 還為我們提供了對所使用的底層類型的抽象。
    // 以後，只有當我們希望物理庫使用double而不是float時，我們
    //才需要更改這個類型定義。

    typedef struct link link_t; 
    //對於struct，將關鍵字'struct'作為原始類型的一部分

在這個class中，我們定期定義函數類型。例如，函數的類型定義可以是這樣的

    typedef int (*comparator)(void*,void*);

    int greater_than(void* a, void* b){
        return a > b;
    }
    comparator gt = greater_than;

它聲明了一個函數類型比較器，接受兩個void*參數並返回一個整數。
## Wow 這裡有介紹了很多的C
不用再擔心了!



