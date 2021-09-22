每個線程使用一個堆棧內存。堆棧“向下增長”——如果一個函數調用另一個函數，那麼堆棧就會擴展到更小的內存地址。棧內存包括非靜態的自動(臨時)變量、參數值和返回地址。如果緩衝區太小，一些數據(例如用戶輸入的值)，那麼其他堆棧變量甚至返回地址都有可能被覆蓋。堆棧內容的精確佈局和自動變量的順序取決於架構和編譯器。然而，通過一些調查工作，我們可以了解如何故意粉碎特定架構的堆棧。

下面的示例演示了返回地址如何存儲在堆棧上。對於特定的32位體系結構[Live Linux Machine](https://cs-education.github.io/sys/#/lessons)，我們確定返回地址存儲在自動變量地址上方兩個指針(8字節)的地址中。代碼故意更改堆棧值，以便當輸入函數返回時，它不會繼續在 main 方法中進行操作，而是跳轉到 exploit 函數。
```cpp
// 覆蓋以下機器上的返回位址：
// http://cs-education.github.io/sys/
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

void breakout() {
    puts("Welcome. Have a shell...");
    system("/bin/sh");
}
void input() {
  void *p;
  printf("Address of stack variable: %p\n", &p);
  printf("Something that looks like a return address on stack: %p\n", *((&p)+2));
  // 讓我們將其更改為指向我們的偷偷摸摸函數的開始。
  *((&p)+2) = breakout;
}
int main() {
    printf("main() code starts at %p\n",main);
    
    input();
    while (1) {
        puts("Hello");
        sleep(1);
    }

    return 0;
}
```
計算機往往有[很多](https://en.wikipedia.org/wiki/Stack_buffer_overflow)方法可以解決這個問題。

