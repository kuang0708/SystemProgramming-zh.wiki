# 記憶體錯誤
## 字符串常量是Read-Only

    char array[] = "Hi!"; // 陣列包含一個可變的副本
    strcpy(array, "OK");

    char *ptr = "Can't change me"; // ptr 指向一些不可變內存
    strcpy(ptr, "Will not work");

字符串字面值是存儲在程序代碼段中的字符數組，它是不可變的。兩個字符串字面值可以共享內存中的相同空間。一個例子:

    char *str1 = "Brandon Chong is the best TA";
    char *str2 = "Brandon Chong is the best TA";
    str1 == str2; // 正確

str1和str2所指向的字符串實際上可能駐留在內存中的相同位置。

然而，Char陣列包含分配給它們的字符串字面值的深層副本，不同的陣列表示不同的記憶體位置。下列字符陣列不在記憶體中的相同位置。

    char arr1[] = "Brandon Chong didn't write this";
    char arr2[] = "Brandon Chong didn't write this";
    arr1 == arr2;         // 錯誤
    &arr1[0] == &arr2[0]; // 錯誤

## Buffer Overflow / Underflow

    int i = 10, array[10];
    for (; i >= 0; i--) array[i] = i;

C對陣列訪問不執行邊界檢查。上面的例子寫入陣列[10]，它超出了陣列的邊界。這可能會破壞stack上的其他變量以及呼叫stack的實現，使您的程序暴露於黑客的攻擊之下。在實踐中，這些overflows通常是由於使用了不安全的library 呼叫或對安全的library呼叫時設置了錯誤的大小限制。

    gets(array); // 讓我們希望輸入比我的陣列短!(永遠不要用 gets)
    fgets(array, 4096, stdin); // Whoops 

## 處理指向範圍外自動變量的指標

    int *f() {
        int result = 42;
        static int imok;
        int *p;
        {
          int x = result;
          p = &x;
        }
        //imok = *p;      // 不行:x已經超出了範圍
        //return &result; // 不行:在函數返回後，result將超出作用域
        return &imok;     // 靜態變量不在stack上
    }

自動變量只有在作用域內才會被綁定到stack內存中。當它們超出作用域後，存儲在它們的記憶體位址中的數據就變成了未定義的。靜態變量駐留在數據段中，即使這些變量不在作用域中，也可以安全地訪問。

## ` sizeof(type *)` 與 `sizeof(type)`

    struct User {
       char name[100];
    };
    typedef struct User user_t;

    user_t *user = (user_t *) malloc(sizeof (user_t *));

在上面的例子中，我們需要為結構分配足夠的字節。相反，我們分配了足夠的字節來保存指針。寫入用戶指標可能會損壞heap。正確的代碼如下所示。

    struct User {
       char name[100];
    };
    typedef struct User user_t;

    user_t *user = (user_t *) malloc(sizeof (user_t));

## 字符串要求`strlen(s)+1`字節
每個字符串必須在最後一個實際字符之後有一個空字節。要存儲字符串`“Hi”`需要3個字節:`[H] [i][\0]`

    char *strdup(const char *input) {     /*複製'input'的值並回傳 */
        char *copy;
        copy = malloc(sizeof (char *));   /* 不!它為指標而不是字符串分配空間 */
        copy = malloc(strlen(input));     /* 幾乎……那麼空結束符呢? */
        copy = malloc(strlen(input) + 1); /* 正確了 */
        strcpy(copy, input);              /* strcpy 將提供空結束符 */
        return copy;
    }

## 初始化記憶體失敗

   void myfunct() {
        char array[10];
        char *p = malloc(10);
        printf("%s %s\n", array, p);
    }
預設情況下，使用`malloc`獲得的自動(stack)變量和堆內存不會初始化為零。上面的函數會導致未定義的行為。
## Double-free

    char *p = malloc(10);
    free(p);
    //  .. 接著 ...
    free(p); 

兩次釋放相同的heap記憶體是錯誤的。
## Dangling Pointers

    char *p = malloc(10);
    strcpy(p, "Hello");
    free(p);
    //  .. 接著...
    strcpy(p,"World"); 

訪問釋放的記憶體會導致未定義的行為。一個防禦性的編程實踐是在釋放內存時將指標設置為NULL，因為沒有其他可靠的方法來檢查指標是否指向有效的位址。下面的macro 完成了這個任務。

    #define safer_free(p) {free(p); (p) = NULL;}


## 忘記複製`getline` Buffer

    #include <stdio.h>
  
    int main(void){
      char *line = NULL;
      size_t linecap = 0;
      char *strings[3];

      // 假設stdin包含“1\n2\n\3\n”
      for (size_t i = 0; i < 3; ++i)
        strings[i] = getline(&line, &linecap, stdin) >= 0 ? line : "";

      // 輸出“3\n3\n\3n”而不是“3\n\2\n1\n”
      for (size_t i = 3; i--;) // i=2,1,0
        printf("%s", strings[i]);
    }

由於`getline`重用了一個buffer，`strings`陣列中的所有指針實際上都指向相同的內存。我們可以通過將`string [i]`的賦值設置為buffer的深層副本來解決這個問題。

       strings[i] = getline(&line, &linecap, stdin) >= 0 ? strdup(line) : "";

有趣的事實:向壞掉的程序版本提供"1\n123456789abcdef\n3\n"可能會導致它輸出"3\n3\n1\n"而不是"3\n3\n3\n"。為什麼會這樣呢?提示:使用Valgrind
# 邏輯和程序流程錯誤
## 在`case`後面忘記`break`

    int flag = 1; // 將會印出全部三行.
    switch (flag) {
    case 1: printf("I'm printed\n");
    case 2: printf("Me too\n");
    case 3: printf("Me three\n");
    }

沒有中斷的Case語句將繼續執行下一個Case語句的代碼。正確的代碼如下所示。最後一條語句的break是沒有必要的，因為在最後一條語句之後沒有更多的case要執行。

    int flag = 1; // 將只會印出"I'm printed\n"
    switch (flag) {
    case 1: 
        printf("I'm printed\n");
        break;
    case 2: 
        printf("Me too\n");
        break;
    case 3: 
        printf("Me three\n");
        break; //非必要的
    }

## Assignment vs Equality Check

    int answer = 3; // 將會印出answer .
    if (answer = 42) { printf("I've solved the answer! It's %d", answer); }

編譯器通常會警告你這個錯誤。如果您真的想執行一個賦值，可以添加一對額外的括號來抑制這些警告。

    ssize_t x;
    if ( (x = read(somefd, somebuf, somenum)) ){
      // 做些甚麼
    }

## 未宣告的或不正確的原型函數

    #include <stdio.h>
    int main(void){
      int start = time();
      printf("%d\n", start);
    }

呼叫library的時間實際上帶有一個參數（一個指向可以接收 `time_t `結構的內存的指針）。編譯器可能無法捕獲此錯誤，因為程序員沒有通過包含 time.h 來提供有效的函數原型。因此，在 C99 及更高版本中調用未聲明的函數是非法的。
## 額外的分號
`for`和`while`語句後面的分號將導致它們被解釋為“空迴圈”。

    int i;
    for (i = 0; i < 5; i++);{
      printf("I'm printed once\n");
    }
    while (i < 10); // 程式進入無限迴圈
      i++;          // 此行將永遠不會執行

在代碼塊中相互相鄰地添加分號是完全合法的，並且會被編譯器忽略。您還可以通過在分號之間或分號與括號之間不加任何東西來省略`for`語句的組件。

    int i = 0;
    for (; i++ < 5;) { // i=1,2,3,4,5
        printf("%d\n", i);;;;;;;;;;;;;
    }

# 其他問題
## C預處理器 macros和優先級
預處理是在程序實際編譯之前執行的操作。它只不過是文本替換，就是複製貼上。考慮以下代碼。

    #define BADD(x,y) x+y
    char buffer[BADD(5,5)*2];

經過預處理後，代碼將與下面的代碼完全相同。

    char buffer[5+5*2];

注意，buffer佔用15字節而不是20字節，因為乘法的優先級高於加法。要防止這種行為，請確保將所有macro變量以及整個macro表達式都用括號括起來。

    #define ADD(x,y) ((x)+(y))

## C Preprocessor Macros和副作用

    #define min(a,b) ((a)<(b) ? (a) : (b))
    int x = 4;
    if (min(x++, 100)) printf("%d is six", x);

條件表達式有效地擴展為x++ < 100 ?X ++: 100，結果X被加了兩次。在使用標準C macros時，沒有好的方法可以防止這些副作用。但是GNU C提供了一些變通方法(僅在使用GCC時有效)。

## **`sizeof(type[]) vs sizeof(type *)`**

    #define ARRAY_LENGTH(A) (sizeof((A)) / sizeof((A)[0]))
    int fixed_length_array[10]; // ARRAY_LENGTH(fixed_length_array) = 10
    int *dynamic_array = malloc(10); // ARRAY_LENGTH(dynamic_array) = 2 or 1

如果有一個聲明的數組變量，如fixed_length_array, sizeof操作符會生成陣列佔用的字節數，並用這個大小除以第一個元素的大小，就會得到陣列中的元素數量。不幸的是，指標的大小總是相同的(8或4字節)，不管它指向的陣列的大小或類型是什麼。只有編譯時聲明的陣列變量(和C99變長數組)才會通過sizeof公開真正的陣列大小。
## `sizeof`and Side-Effects

   int a = 0;
    size_t size = sizeof(a++);
    printf("size: %lu, a: %d", size, a);

此代碼輸出內容如下:

    size: 4, a: 0

在大多數情況下，傳遞給sizeof的表達式實際上不會在運行時計算，因為表達式的類型(即大小)可以在編譯時計算。儘管C99變長陣列也有例外，因為它們的大小是在運行時確定的。