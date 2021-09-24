# 什麼是讀寫器問題？
假設您有一個被許多線程使用的鍵-值映射數據結構。如果數據結構沒有被寫入，那麼多個線程應該能夠同時查找(讀)值。寫線程不是很合群——為了避免數據損壞，一次只有一個線程可以修改(`write`)數據結構(並且此時沒有讀取器可以讀取)。

這是讀者寫作問題的一個例子。也就是說，我們如何高效地同步多個讀寫器和寫入器，使多個讀寫器可以一起讀，而一個寫入器獲得獨占訪問?

下面顯示了一個錯誤的嘗試("lock"是`pthread_mutex_lock`的縮寫):
## 嘗試 #1

<table><tr><td>
<pre>
read() {
  lock(&m)
  // 讀
  unlock(&m)
}
</pre>
</td><td>
<pre>
write() {
  lock(&m)
  // 寫
  unlock(&m)
}
</pre></td></tr></table>

至少我們的第一次嘗試不會受到數據損壞的影響（讀者必須等待作家正在寫作，反之亦然）！然而，讀者還必須等待其他讀者。所以讓我們嘗試另一個實現..

## 嘗試 #2

<table><tr><td>
<pre>read() {
  while(writing) {/*spin*/}
  reading = 1
  // 讀
  reading = 0
}
</pre>
</td><td>
<pre>write() {
  while(reading || writing) {/*spin*/}
  writing = 1
  // 寫
  writing = 0
}
</pre></td></tr></table>

我們的第二次嘗試遇到了競爭條件——想像一下，如果兩個線程同時調用`read`和 `write`(或都調用寫)。兩個線程都可以繼續!其次，我們可以有多個讀者和多個作者，所以讓我們跟踪讀者或作者的總數量。這就引出了第三個嘗試。
## 嘗試 #3
請記住`pthread_cond_wait`執行三個操作。首先，它原子地解鎖互斥鎖，然後進入休眠狀態(直到它被`pthread_cond_signal`或`pthread_cond_broadcast`喚醒)。第三，被喚醒的線程必須在返回之前重新獲得互斥鎖。因此，實際上只有一個線程可以在 lock 和 unlock() 方法定義的臨界區中運行。

下面的實現 #3 確保如果有任何寫入器在寫入，則讀取器將進入 cond_wait。
```cpp
read() {
    lock(&m)
    while (writing)
        cond_wait(&cv, &m)
    reading++;

/* 在這! */

    reading--
    cond_signal(&cv)
    unlock(&m)
}
```
然而，一次只能讀取一個讀取器，因為候選 #3 沒有解鎖互斥鎖。閱讀前解鎖更好的版本：
```cpp
read() {
    lock(&m);
    while (writing)
        cond_wait(&cv, &m)
    reading++;
    unlock(&m)
/* Read here! */
    lock(&m)
    reading--
    cond_signal(&cv)
    unlock(&m)
}
```
這是否意味著 writer 和 reader 可以同時讀寫?不!首先，請記住 cond_wait 要求線程在返回之前重新獲取互斥鎖。因此，一次只能有一個線程在臨界區(用**標記)內執行代碼!

```cpp
read() {
    lock(&m);
**  while (writing)
**      cond_wait(&cv, &m)
**  reading++;
    unlock(&m)
/* 在這裡讀取 */
    lock(&m)
**  reading--
**  cond_signal(&cv)
    unlock(&m)
}
```
Writer 必須等待每個人。互斥由鎖保證。
```cpp
write() {
    lock(&m);
**  while (reading || writing)
**      cond_wait(&cv, &m);
**  writing++;
**
** /* 在這裡寫! */
**  writing--;
**  cond_signal(&cv);
    unlock(&m);
}
```

上面的候選#3也使用`pthread_cond_signal`;這只會喚醒一個線程。例如，如果許多讀者都在等待作者完成，那麼只有一個熟睡的讀者會從睡眠中被喚醒。讀取器和寫入器應該使用`cond_broadcast`，以便所有線程都應該被喚醒並檢查它們的 while 迴圈條件。

## 飢餓的 writers
上面的三號候選人正飽受飢餓之苦。如果讀者不斷到達，那麼寫入者將永遠無法繼續(“閱讀”計數永遠不會降為零)。這就是所謂的飢餓，在負重的情況下會被發現。我們的解決方案是為寫入器實現一個有邊界的等待。如果一個作者來了，他們仍然需要等待現有的讀者，但是未來的讀者必須被放置在一個 “holding pen” 中，等待作者完成。 “holding pen” 可以使用一個變量和一個條件變量來實現(這樣我們就可以在寫入器完成時喚醒線程)。

我們的計劃是，當一個寫入器到達時，在等待當前的讀取器完成之前，註冊我們的寫入意圖(通過遞增一個計數器'寫入器')。畫下面,
```cpp
write() {
    lock()
    writer++

    while (reading || writing)
        cond_wait
    unlock()
  ...
}
```
當 writer 非零時，傳入的讀者將不被允許繼續。注意 'writer' 表示有一個寫入者已經到達，而 'reading' 和 'writing' 計數器表示有一個活躍的 reader 或 writer。
```cpp
read() {
    lock()
    // 到達*後* writer 到達的 reader 將不得不在這裡等待！
    while(writer)
        cond_wait(&cv,&m)

    // 有活躍 writer 時到達的 reader 
    // 也會等
    while (writing) 
        cond_wait(&cv,&m)
    reading++
    unlock
  ...
}
```

## 嘗試 #4
下面是我們針對 Reader-Writer 問題的第一個有效解決方案。注意，如果您繼續閱讀關於“Reader Writer問題”的內容，那麼您將發現我們通過賦予 Writer 優先訪問鎖的權限解決了“Second Reader Writer問題”。這個解決方案不是最優的。然而，它滿足了我們最初的問題(N個活躍 Reader ，單個活躍 Writer，如果有一個持續的 Reader 流，可以避免 Writer 的飢餓)。

你能找出任何改進嗎?例如，如何改進代碼，使我們只喚醒 Reader 或一個 Writer ?
```cpp

int writers; // 想要進入臨界區的寫入線程數（其中部分或全部可能被阻塞）
int writing; // 實際寫入 C.S. 的線程數（只能為零或一）
int reading; // 實際在 C.S. 內部讀取的線程數
// 如果寫入 !=0 則讀取必須為零（反之亦然）
reader() {
    lock(&m)
    while (writers)
        cond_wait(&turn, &m)
    // 不需要等待 while（寫在這裡）因為我們只能退出上面的循環
    // 當寫入為零時
    reading++
    unlock(&m)

  // 在這裡讀取

    lock(&m)
    reading--
    cond_broadcast(&turn)
    unlock(&m)
}

writer() {
    lock(&m)  
    writers++  
    while (reading || writing)   
        cond_wait(&turn, &m)  
    writing++  
    unlock(&m)  
    // 在這裡進行寫作
    lock(&m)  
    writing--  
    writers--  
    cond_broadcast(&turn)  
    unlock(&m)  
}
```