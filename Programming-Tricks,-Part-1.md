##  使用`cat`作為 IDE


誰會需要編輯器? IDE 嗎?我們可以用 cat!您已經看到使用 cat 來讀取文件的內容，但它也可以用於讀取標準輸入並將其發送回標準輸出。

    $ cat
    HELLO
    HELLO
要完成從輸入的讀取，請按下關閉後輸入 `CTRL-D`

讓我們使用`cat`將標準輸入發送到文件。我們將使用'>'將其輸出重定向到一個文件:

    $ cat > myprog.c
    #include <stdio.h>
    int main() {printf("Hi!");return 0;}
(小心!不允許刪除和撤銷…)完成後按`CTRL-D`

## 用`perl`正則表達式編輯您的代碼(也就是“記住您的perl pie”)

如果你有幾個文本文件(例如源代碼)需要修改，一個有用的技巧是使用正則表達式。 `perl`使在適當的地方編輯文件變得非常容易。只要記住'perl pie'和在網上搜尋…

舉一個例子。假設我們想要將當前目錄下所有.c文件中的序列“Hi”更改為“Bye”。然後我們可以編寫一個簡單的替換模式，它將在所有文件的每一行上同時執行:

    $ perl -p -i -e 's/Hi/Bye/' *.c
(如果你弄錯了，不要驚慌，原始文件仍然存在;顯然使用正則表達式，除了將Hi改為Bye，你還可以做更多的事情。

## 使用你的殼層 `!!`
要重新運行最後一條命令，只需輸入`!!`和按`return`以g開頭的最後一條命令，請輸入`!g`並按`return`


## 使用你的殼層 `&&`
厭倦了運行`make`或`gcc`然後運行程序，如果它編譯好了?相反，使用 && 將這些命令鏈接在一起

    $ gcc program.c && ./a.out

## Make can do more than make
您還可以嘗試在Makefile中放入一行將編譯的代碼，然後運行您的程序。

    run : $(program)
        ./$(program)

然後運行
    
    $ make run

將確保您所做的任何更改都已編譯，並一次性運行您的程序。也適合一次測試多個輸入。儘管您可能更願意為此編寫一個普通的 shell 腳本。

## 你的鄰居工作效率太高了嗎?”C pre-processors的救援!

使用 C 預處理器重新定義常見的關鍵字，例如:

    #define if while
提示:將這一行放到一個標準的include文件中，例如/usr/include/stdio.h

## 如果 C pre-processors，誰還需要函數呢?

好吧，這更像是一個陷阱。當使用看起來像函數時要小心…

    #define min(a,b) a<b?a:b

對於 a 和 b 的最小值的完美合理的定義。然而， pre-processor只是一個簡單的文本分析器，所以優先級可以咬你:

    int value = -min(2,3); // Should be -2?
是擴大到

    int value = -2<3 ? 2 :3; // Oops.. result will be 2

部分修復是用 () 包裝每個參數和整個表達式:

    #define min(a,b) (  (a) < (b) ?(a):(b) )

然而，這仍然不是一個函數!例如，你可以看到為什麼 min(i++，10) 可能會增加 i 一兩次!?