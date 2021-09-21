# Strings, Structs, and Gotcha's
## 甚麼是string?
![](https://camo.githubusercontent.com/c0e91fa1595480f4e1ba8d05d56dcb42bef05f685d83dfed7d6511a358136302/68747470733a2f2f692e696d6775722e636f6d2f43677378795a622e706e67)
在C語言中，由於歷史原因，我們使用以[Null結尾](https://en.wikipedia.org/wiki/Null-terminated_string)的字符串而不是以[Length Prefixed](https://en.wikipedia.org/wiki/String_(computer_science)#Length-prefixed) 的字符串。對於您的日常編程來說，這意味著您需要記住null字符!在C語言中，字符串被定義為一串字節，直到你達到'\0'或Null字節。
## Two places for strings
當你定義一個常量字符串(即`char* str = "constant"`形式的字符串)時，該字符串存儲在**read-only**的數據段或代碼段中，這意味著任何修改字符串的嘗試都會導致段錯誤。

但是，如果是`malloc`的空間，則可以將該字符串更改為他們想要的任何字符串。
## 記憶體管理不善
一個常見的問題是，當您編寫以下內容時

    char* hello_string = malloc(14);
                       ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___
    // hello_string ----> | g | a | r | b | a | g | e | g | a | r | b | a | g | e |
                       ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾
    hello_string = "Hello Person!";
    // (文本段中的常量字符串)
    // hello_string ----> [ "H" , "e" , "l" , "l" , "o" , " " , "P" , "e" , "r" , "s" , "o" , "n" , "!" , "\0" ]
                       ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___
    // memory_leak -----> | g | a | r | b | a | g | e | g | a | r | b | a | g | e |
                       ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾
    hello_string[9] = 't'; //segfault!!

我們做了什麼?我們為14字節分配了空間，重新分配了指針，並成功地進行了分段!記住要跟踪指針在做什麼。你可能想要做的是使用一個`string.h`函數`strcpy`。

    strcpy(hello_string, "Hello Person!");

## 記住NULL字節!
忘記用NULL結束字符串對字符串有很大的影響!邊界檢查很重要。 wiki書中提到的重點錯誤部分原因就是這個。
## 我在哪裡可以找到所有這些功能的深入和任務綜合解釋?
[Right Here!](https://linux.die.net/man/3/string)
## 字符串信息/比較: `strlen` `strcmp`
`Int strlen(const char *s)`返回不包括空字節的字符串長度

`Int strcmp(const char *s1, const char *s2)`返回一個整數，確定字符串的字典順序。如果s1在字典中位於s2之前，則返回-1。如果兩個字符串相等，則為0。其他1。

對於大多數這些函數，他們希望字符串是可讀的，而不是NULL，但當你傳遞NULL時，有未定義的行為。
## 字符串改變:`strcpy ``strcat ``strdup`
`char *strcpy(char *dest, const char *src)`將`src`處的字符串複製到`dest`，假設dest有足夠的空間存放src

`char *strcat(char *dest, const char *src)`將`src`處的字符串連接到目的地的末尾。這個函數假設在目的地的末尾有足夠的空間容納`src`，包括NULL字節

`char *strdup(const char *dest)`返回該字符串的一個`malloc`'ed副本。
## 字符串搜索: `strchr ``strstr`
`char *strchr(const char *haystack, int Needle) `返回指向 `haystack `中第一個出現的 Needle 的指針。如果沒有找到，則返回 `NULL`。

`char *strstr(const char *haystack, const char *needle) `同上，但這次是一個字符串！
## 字符串標記: `strtok`
一個危險但有用的函數strtok接受一個字符串並對其進行標記。這意味著它將把字符串轉換成單獨的字符串。這個函數有很多規格，所以請閱讀手冊，下面是一個虛構的例子。

    #include <stdio.h>
    #include <string.h>

    int main(){
        char* upped = strdup("strtok,is,tricky,!!");
        char* start = strtok(upped, ",");
        do{
            printf("%s\n", start);
        }while((start = strtok(NULL, ",")));
        return 0;
    }

輸出

    strtok
    is
    tricky
    !!

如果我改變`upped`會發生甚麼事?

    char* upped = strdup("strtok,is,tricky,,,!!");

## 記憶體移動:`memcpy`和`memmove`
為什麼`memcpy`和`memmove`都在`<string.h>`中?因為字符串本質上是原始記憶體，末尾有一個空字節!

`void *memcpy(void *dest, const void *src, size_t n)`將從`src`到`dest`移動`n`個字節。這是我的機器例子中的經典作品之一，因為很多時候，valgrind無法挑選它，因為它看起來像在你的機器上工作。當自動分級器命中，失敗。考慮一下更安全的版本。

`Void *memmove(Void *dest, const Void *src, size_t n)`做同樣的事情，但如果記憶體區域重疊，那麼它保證所有的字節將被正確複製。
## 所以甚麼是`struct`?
在低級別的術語中，結構體只是一塊連續的內存，僅此而已。就像數組一樣，結構體有足夠的空間來保存它的所有成員。但與數組不同的是，它可以存儲不同的類型。考慮上面聲明的contact結構

    struct contact {
        char firstname[20];
        char lastname[20];
        unsigned int phone;
    };

    struct contact person;

短暫的一邊

    /* 很多時候，我們會使用下面的typdef
    所以我們可以寫contact contact1*/

    typedef struct contact contact;
    contact person;

    /* 你也可以像這樣聲明結構來獲得
    它在一個表述中完成 */
    typedef struct optional_name {
        ...
    } contact;

如果在沒有進行任何優化和重新排序的情況下編譯代碼，則可以預期每個變量的地址如下所示。

    &person           // 0x100
&person.firstname // 0x100 = 0x100+0x00
&person.lastname  // 0x114 = 0x100+0x14
&person.phone     // 0x128 = 0x100+0x28

因為你的編譯器只會說"預留這麼多空間，我會去計算你想要寫入的變量的偏移量"
## 這些offsets是什麼意思?
偏移量是變量開始的位置。 phone變量從`0x128`字節開始，並持續到sizeof(int)字節，但並不總是如此。**Offsets 並不決定變量的結束位置**。考慮一下您在許多內核代碼中看到的以下hack。

    typedef struct {
        int length;
        char c_str[0];
    } string;

    const char* to_convert = "person";
    int length = strlen(to_convert);

    // 讓我們轉換成一個c字符串
    string* person;
    person = malloc(sizeof(string) + length+1);
    /*
    目前，我們的記憶體看起來是這樣的，黑色的地方有垃圾
           ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___
     person = |   |   |   |   |   |   |   |   |   |   |   |
           ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾
    */


    person->length = length;
    /*
    這將以下值寫入頭四個字節剩下的仍然是垃圾
           ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___
     person = | 0 | 0 | 0 | 6 |   |   |   |   |   |   |   |
           ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾
    */


    strcpy(person->c_str, to_convert);
    /*
    現在我們的字符串在結構體的末尾被正確地填充了
           ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ____
     person = | 0 | 0 | 0 | 6 | p | e | r | s | o | n | \0 |
           ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾‾
    */

    strcmp(person->c_str, "person") == 0 //The strings are equal!

## 但不是每個 structs 都是完美的
結構可能需要[填充](http://www.catb.org/esr/structure-packing/)(教程)。這是因為在早期(甚至現在)，當你必須從內存中獲取地址時，你必須在32位或64位塊中做它。這也意味著您只能請求該地址的倍數。這意味著

    struct picture{
        int height;
        pixel** data;
        int width;
        char* enconding;
    }
    // 你認為圖案會是:
               height      data         width     encoding
               ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___
    picture = |       |               |       |               |
               ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾
概念上是這樣的

    struct picture{
        int height;
        char slop1[4];
        pixel** data;
        int width;
        char slop2[4];
        char* enconding;
    }
               height   slop1       data        width   slop2  encoding
               ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___
    picture = |       |       |               |       |       |               |
               ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾

這是在64位系統上。但情況並非總是如此，因為有時您的處理器支持非對齊訪問。這意味著什麼?有兩個選項可以設置屬性

    struct __attribute__((packed, aligned(4))) picture{
        int height;
        pixel** data;
        int width;
        char* enconding;
    }
    // Will look like this
               height       data        width     encoding
               ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___
    picture = |       |               |       |               |
               ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾
但是現在，每次我想要訪問`data`或`encoding`，我必須做兩次內存訪問。您可以做的另一件事是重新排序結構，儘管這不總是可能的

    struct picture{
        int height;
        int width;
        pixel** data;
        char* enconding;
    }
    // You think picture looks like this
               height   width        data         encoding
               ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___
    picture = |       |       |               |               |
               ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾ ‾‾‾

