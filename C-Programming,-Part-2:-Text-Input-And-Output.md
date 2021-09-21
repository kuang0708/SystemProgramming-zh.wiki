#  印出至Streams
## 如何將字符串、整型數、字符打印到標準輸出Streams?
使用`printf`。第一個參數是一個格式字符串，其中包含要打印的數據的佔位符。常用的格式說明符是`%s`將參數視為c字符串指標，一直打印所有字符，直到到達null字符;`%d`將參數打印為整數;`%p`將參數打印為內存位址。

下面是一個簡單的例子:

    char *name = ... ; int score = ...;
    printf("Hello %s, your result is %d\n", name, score);
    printf("Debug: The string and int are stored at: %p and %p\n", name, &score );
    // name已經是一個char指標了，它指向陣列的開始。
    // 我們需要“&”來得到int變數的位址

預設情況下，為了提高性能，`printf`在緩衝區滿了或輸出換行之前(通過調用write)不會實際寫入任何內容。
## 我還能如何打印字符串和單個字符?
使用`puts(name)`和`putchar(c)`，其中name是指向c字符串的指標，而c只是一個`char`
## 如何打印到其他file streams?
使用`fprintf( _file_ ， "Hello %s, score: %d"， name, score);`其中_file_是預設的'stdout' 'stderr'或由`fopen`或`fopen`回傳的FILE指標
## 我能使用file descriptor嗎?
是的!只需使用`dprintf(int fd, char* format_string，…);`請記住，流可能被緩衝，因此需要確保將數據寫入file descriptor
## 我該如何打印數據到一個C字符串?
使用`sprintf `或是`snprintf`為更好

    char result[200];
    int len = snprintf(result, sizeof(result), "%s:%d", name, score);

Snprintf回傳寫入的字符數，不包括終止字節。在上面的示例中，將會是最大值199。 snprintf的回傳值是在給定足夠空間的情況下寫入的長度，不包括結束的NULL字節。

    char x[5];
    int size = snprintf(x, 5, "%s%s%s", "12", "34", "56"); // writes "1234" + null
    printf("%d\n", size); // output 6

來源:[這個StackOverflow貼文](https://stackoverflow.com/questions/12746885/why-use-asprintf-instead-of-sprintf)和手冊。
## 如果我真的想要`printf`去呼叫`write`而不需要換行呢?
使用`fflush(FILE* inp)`。文件的內容將被寫入。如果我想寫沒有換行的“Hello World”，我可以這樣寫。

    int main(){
        fprintf(stdout, "Hello World");
        fflush(stdout);
        return 0;
    }

## `perror`有甚麼幫助呢?
假設您有一個函數調用剛剛失敗(因為您檢查了手冊，它是一個失敗的回傳代碼)。` perror(const char* message)`將打印錯誤的英文版本到stderr

    int main(){
        int ret = open("IDoNotExist.txt", O_RDONLY);
        if(ret < 0){
            perror("Opening IDoNotExist:");
        }
        //...
        return 0;
    }

# 解析輸入
## 如何從字符串中解析數字?
使用`long int strtol(const char *nptr, char **endptr, int base);`或者`long long int` `strtoll(const char *nptr, char **endptr, int base);`

這些函數做的是把你的字符串*nptr的指標和一個基數(如二進制，八進制，十進制，十六進制等)和一個可選的指標endptr，並回傳一個解析值。
  
    int main(){
    const char *nptr = "1A2436";
    char* endptr;
    long int result = strtol(nptr, &endptr, 16);
    return 0;
}

不過要小心!錯誤處理很棘手的，因為函數不會回傳值錯誤代碼。如果你給它一個不是數字的字符串，它將回傳0。這意味著你不能區分一個有效的“0”和一個無效的字符串。有關無效值和越界值的漫步行為的詳細信息，請參閱手冊。一個更安全的替代方法是使用`sscanf`(並檢查回傳值)。

    int main(){
        const char *input = "0"; // or "!##@" or ""
        char* endptr;
        long int parsed = strtol(input, &endptr, 10);
        if(parsed == 0){
            // 要是輸入的字符串不是一個有效的 base-10數字，或它真的是零!
        }
        return 0;
    }

## 我該如何解析輸入使用`scanf`成參數?
使用' scanf '(或' fscanf '或' sscanf ')分別從預設輸入流、任意arbitrary file stream或C字符串獲得輸入。檢查回值傳以查看解析了多少項是一個好主意。 ' scanf '函數需要有效的指標。傳入錯誤指標值是常見的錯誤來源。例如:

    int *data = (int *) malloc(sizeof(int));
    char *line = "v 10";
    char type;
    // 好的練習:檢查scanf解析行並讀取兩個值:
    int ok = 2 == sscanf(line, "%c %d", &type, &data); // pointer error

我們希望將字符值寫入c，將整數值寫入malloc'd內存。但是，我們傳遞的是數據指標的位址，而不是指標指向的對象!所以`sscanf`會改變指標本身。例如，指標現在將指向位址10，所以這段代碼將失敗，例如，當free(data)被呼叫。
## 如何阻止scanf造成的buffer overflow?
下面的代碼假設scanf不會將超過10個字符(包括終止字節)讀入buffer 。

    char buffer[10];
    scanf("%s",buffer);

你可以包含一個可選的整數來指定有多少個字符，不包括終止字節:

    char buffer[10];
    scanf("%9s", buffer); // 從輸入中讀取最多9個字符(為第10個字節留出空間作為結束字節)

## 為什麼使用`gets`會危險?我應該用什麼代替呢?
下面的代碼容易發生buffer overflow。它假定或相信輸入行將不超過10個字符，包括終止字節。

    char buf[10];
    gets(buf); //記住陣列名是指陣列的第一個字節

`gets`在C99標準中已棄用，並已從最新的C標準(C11)中刪除。程序應該使用`fgets`或`getline`。
其中各有如下結構:

    char *fgets (char *str, int num, FILE *stream); 

    ssize_t getline(char **lineptr, size_t *n, FILE *stream);

這裡有一個簡單、安全的方法來閱讀一行。超過9個字符的行將被截斷:

    char buffer[10];
    char *result = fgets(buffer, sizeof(buffer), stdin);

如果出現錯誤或到達文件末尾，則結果為NULL。注意，與`gets`不同，`fgets`將換行複製到buffer，您可能想要丟棄它

    if (!result) { return; /* 沒有數據-不讀取buffer的內容 */}

    int i = strlen(buffer) - 1;
    if (buffer[i] == '\n') 
        buffer[i] = '\0';

## 該如何使用`**getline**`?
`getline`的優點之一是它會自動(重新)在堆上分配一個足夠大的buffer。

    // ssize_t getline(char **lineptr, size_t *n, FILE *stream);

     /* 設置buffer和大小為0;他們將被改變getline */
    char *buffer = NULL;
    size_t size = 0;
    
    ssize_t chars = getline(&buffer, &size, stdin);

    // 如果有換行符，則丟棄換行符，
    if (chars > 0 && buffer[chars-1] == '\n') 
    buffer[chars-1] = '\0';

    // 閱讀下一行
    // 已經存在的buffer將會被重新使用，或是，如果是必要的，
    // 它將會是 `free`'d ，為一個新的且更大的 buffer 會`malloc`'d
    chars = getline(&buffer, &size, stdin);

    // 接著...不要忘記釋放buffer!
    free(buffer);


