## 警告 - 問題編號可能會發生變化

# 記憶體和字符

## Q1.1
在下面的示例中，哪些變量可以保證打印零值？

```cpp
int a;
static int b;

void func() {
   static int c;
   int d;
   printf("%d %d %d %d\n",a,b,c,d);
}
```
## Q1.2
在下面的示例中，哪些變量可以保證打印零值？

```cpp
void func() {
   int* ptr1 = malloc( sizeof(int) );
   int* ptr2 = realloc(NULL, sizeof(int) );
   int* ptr3 = calloc( 1, sizeof(int) );
   int* ptr4 = calloc( sizeof(int) , 1);
   
   printf("%d %d %d %d\n",*ptr1,*ptr2,*ptr3,*ptr4);
}
```

## Q1.3
解釋以下嘗試複製字符中的錯誤。

```cpp
char* copy(char*src) {
 char*result = malloc( strlen(src) ); 
 strcpy(result, src); 
 return result;
}
```

## Q1.4
為什麼以下嘗試複製字符有時會起作用有時會失敗？

```cpp
char* copy(char*src) {
 char*result = malloc( strlen(src) +1 ); 
 strcat(result, src); 
 return result;
}
```

## Q1.5
解釋以下嘗試複製字符串的代碼中的兩個錯誤。

```cpp
char* copy(char*src) {
 char result[sizeof(src)]; 
 strcpy(result, src); 
 return result;
}
```

## Q1.6
以下哪項是合法的？

```cpp
char a[] = "Hello"; strcpy(a, "World");
char b[] = "Hello"; strcpy(b, "World12345", b);
char* c = "Hello"; strcpy(c, "World");
```

## Q1.7
完成函數指針 typedef 以聲明一個指向接受 void* 參數並返回 void* 的函數的指針。將您的類型命名為“pthread_callback”

```cpp
typedef ______________________;
```

## Q1.8
除了函數參數之外，線程堆棧中還存儲了什麼？

## Q1.9
僅使用 `strcpy` `strlen`和指針算法實現一個版本的 `char* strcat(char*dest, const char*src)`

```cpp
char* mystrcat(char*dest, const char*src) {

  ? Use strcpy strlen here

  return dest;
}
```
## Q1.10
使用循環和無函數調用實現 size_t strlen(const char*) 版本

```cpp
size_t mystrlen(const char*s) {

}
```

## Q1.11
確定以下 `strcpy`實現中的三個錯誤。

```cpp
char* strcpy(const char* dest, const char* src) {
  while(*src) { *dest++ = *src++; }
  return dest;
}
```

# Printing

## Q2.1

發現兩個錯誤！
```
fprintf("You scored 100%");
```

# 格式化並打印到檔案
## Q 3.1
完成以下代碼以打印到文件。將名稱、逗號和分數打印到文件“result.txt”

```cpp
char* name = .....;
int score = ......
FILE *f = fopen("result.txt",_____);
if(f) {
    _____
}
fclose(f);
```

# 打印到字符

## Q 4.1

如何將變量a、mesg、val和ptr的值打印到字符串中?將a打印為整數，將mesg打印為C字符串，將val打印為雙值val，將ptr打印為十六進制指針。您可以假設mesg指向一個短的C字符串(<50個字符)。額外的好處:如何使代碼更加健壯或能夠處理這些問題?

```cpp
char* toString(int a, char*mesg, double val, void* ptr) {
   char* result = malloc( strlen(mesg) + 50);
    _____
   return result;
}
```

# 輸入解析

## Q 5.1
為什麼要檢查 sscanf 和 scanf 的返回值？

## Q 5.2
為什麼“gets”是危險的？

## Q 5.3
編寫一個使用 `getline`的完整程序。確保您的程序沒有記憶體缺少。

## Heap 記憶體

什麼時候用 calloc 而不是 malloc?realloc 什麼時候有用?

(待辦事項-把這個問題移到另一個頁面)程序員在下面的代碼中犯了什麼錯誤?是否有可能修復它 i)使用堆內存? Ii)使用全局(靜態)內存?

```cpp
static int id;

char* next_ticket() {
  id ++;
  char result[20];
  sprintf(result,"%d",id);
  return result;
}
```