# 主題
* C 字符串表示形式
* C 字符串作為指標
* Char p[]vs Char * p
* 簡單的 C 字符串函數(strcmp, strcat, strcpy)
* 運算符字符
* Sizeof x vs x*
* Heap 記憶體中
* 調用 Heap 分配
* 順從的指標
* 取址運算符
* 指標的算術
* 字符串重複
* 字符串截斷
* 雙重釋放錯誤
* 字符串字面值
* 打印格式
* 記憶體越界錯誤
* 靜態記憶體
* fileio POSIX vs. C library
* C io fprintf 和 printf
* POSIX 文件 IO (讀，寫，打開)
* Buffering 的標準輸出
# 問題/練習
* 下面打印出來的是什麼

```cpp
    int main(){
        fprintf(stderr, "Hello ");
        fprintf(stdout, "It's a small ");
        fprintf(stderr, "World\n");
        fprintf(stdout, "place\n");
        return 0;
    }
```
* 以下兩種聲明有什麼不同?`sizeof `的回傳是多少?

```cpp
    char str1[] = "another";
    char *str2 = "another one";
```
* 在 C 語言中，甚麼是 string?
* 編寫一個簡單的`my_strcmp`。那麼`my_strcat`, `my_strcpy`，或者`my_strdup`呢?好處:編寫函數時只遍歷字符串一次。
* 以下內容通常應該回傳什麼?

```cpp
    int *ptr;
    sizeof(ptr);
    sizeof(*ptr);
```
* `malloc`是什麼?它和`calloc`有什麼不同。一旦記憶體`malloced`，我如何使用`realloc`?
* 甚麼是`&`運算符?那`*`呢?
* 指標算術。假設以下位址。以下是哪些轉變?

```cpp
    char** ptr = malloc(10); //0x100
    ptr[0] = malloc(20); //0x200
    ptr[1] = malloc(20); //0x300
```
```cpp
     * `ptr + 2`
     * `ptr + 4`
      * `ptr[0] + 4`
      * `ptr[1] + 2000`
      * `*((int)(ptr + 1)) + 3`
```
* 我們如何防止 double free errors?
* 打印字符串、`int`或`char`的 printf 說明符是什麼?
* 以下代碼有效嗎?如果是這樣,為什麼?輸出位於哪裡?

```cpp
    char *foo(int var){
        static char output[20];
        snprintf(output, 20, "%d", var);
        return output;
    }
```

* 編寫一個函數，它接受一個字符串並打開該文件，每次打印 40 字節的文件，但每次打印都會反轉字符串(嘗試使用POSIX API)。
* POSIX 文件描述符模型和 C 的 `FILE*` 之間有什麼區別(即使用了什麼函數調用，哪些是緩衝的)?POSIX是否在內部使用 C 的`FILE*`，反之亦然?


 [Back: C Programming, Part 5: Debugging](https://github.com/kuang0708/SystemProgramming-zh/wiki/C-Programming,-Part-5:-Debugging)