# 主題
Coffman 條件，資源分配圖，用餐哲學家

* 失敗的 DP 的解決方案
* 活結 DP 的解決方案
* 工作 DP 解決方案:優點/缺點
# 問題
* 什麼是 Coffman 條件?
* 每個 Coffman 條件是什麼意思?(例如，你能否提供每一種的定義?)
* 給出一個依次打破每個 Coffman 條件的真實實例。需要考慮的情況:畫家、油漆、畫筆等。你如何保證工作能完成?
* 能夠識別 Dining Philosophers 代碼何時會導致死鎖(或不會)。例如，如果您看到以下代碼片段，那麼哪個 Coffman 條件不滿足?

```cpp
// 獲取兩個結或不獲取
pthread_mutex_lock( a );
if( pthread_mutex_trylock( b ) ) { /*failed*/
   pthread_mutex_unlock( a );
   ...
}
```
* 如果呼叫一個線程
```cpp
  pthread_mutex_lock(m1) // 成功
  pthread_mutex_lock(m2) // blocks
```
呼叫另一個線程
```cpp
  pthread_mutex_lock(m2) // 成功
  pthread_mutex_lock(m1) // blocks
```
會發生什麼？為什麼？如果第三個線程調用 `pthread_mutex_lock(m1)` 會發生什麼？

* 有多少進程被阻塞？通常假設一個過程能夠完成，如果它能夠獲得下面列出的所有資源。
     * P1 獲得 R1
     * P2 獲得 R2
     * P1 獲得 R3
     * P2 等待 R3
     * P3 獲得 R5
     * P1 獲得 R4
     * P3 等待 R1
     * P4 等待 R5
     * P5 等待 R1

(畫出資源圖！)
