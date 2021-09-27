* [帶有交互式 MC 問題的 Wiki](https://angrave.github.io/SystemProgramming/networkingreviewquestions.html)
* 請參閱[編碼問題 ](https://github.com/angrave/SystemProgramming/wiki/Networking%3A-Review-Questions#coding-questions)
* 見[簡答題](https://github.com/angrave/SystemProgramming/wiki/Networking%3A-Review-Questions#short-answer-questions) 
* 參見 [MP 可穿戴](https://cs241.cs.illinois.edu/)食物思考問題

# 簡答題

## Q1
甚麼是 socket?

## Q2
監聽端口 1000 和端口 2000 有什麼特別之處?

* 端口 2000 的速度是端口 1000 的兩倍
* 端口 2000 比端口 1000 快一倍
* 端口 1000 需要根權限
* 沒有什麼

## Q3
描述 IPv4 和 IPv6 之間的一個重要區別

## Q4
您何時以及為何使用 ntohs？

## Q5
如果主機地址是 32 位元，我最有可能使用哪種 IP 方案？ 128位？

## Q6
哪種常用網絡協議是基於數據包的，可能無法成功傳送數據？

## Q7
哪種通用協議是基於流的，並且在數據包丟失時會重新發送數據？

## Q8
什麼是 SYN ACK ACK-SYN 握手？

## Q9
下列哪一個不是 TCP 的特性?

* 包重新排序
* 流控制
* 包 re-tranmission
* 簡單的錯誤檢測
* 加密

## Q10
什麼協議使用序列號？它們的初始值是多少？為什麼？

## Q11
構建 TCP 服務器所需的最少網絡調用是多少？他們的正確順序是什麼？

## Q12
構建 TCP 客戶端所需的最少網絡調用是多少？他們的正確順序是什麼？

## Q13
你什麼時候會在 TCP 客戶端上呼叫 bind ？

## Q14 
套接字綁定監聽接受的目的是什麼？

## Q15
上面哪個呼叫可以阻塞，等待新的客戶端連接？

## Q16
什麼是 DNS？它對你有什麼作用？哪個 CS241 網絡呼叫會為您使用它？

## Q17
對於 getaddrinfo，如何指定服務器套接字？

## Q18
為什麼 getaddrinfo 會生成網絡數據包？

## Q19
哪個網絡調用指定了允許的積壓的大小？

## Q20
哪個網絡調用返回一個新的文件描述符？

## Q21
什麼時候使用 passive sockets ?

## Q22
什麼時候 epoll 比 select 更好？什麼時候選擇比 epoll 更好的選擇？ 

## Q23
`write(fd, data, 5000)` 是否總是發送 5000 字節的數據？什麼時候可以失敗？

## Q24 
網絡地址轉換 (NAT) 如何工作？


## Q25
@MCQ 假設網絡在客戶端和服務器之間有 20 毫秒的傳輸時間，那麼建立 TCP 連接需要多長時間？ 20 ms 40 ms 100 ms 60 ms @ANS 3 次握手 @EXP @END


## Q26
HTTP 1.0 和 HTTP 1.1 之間有哪些區別？如果網絡有 20 毫秒的傳輸時間，從服務器到客戶端傳輸 3 個文件需要多少毫秒？ HTTP 1.0 和 HTTP 1.1 之間花費的時間有何不同？


# Coding questions
## Q 2.1

寫入到網絡套接字可能不會發送所有的字節，而且可能會由於信號而中斷。檢查write的返回值以實現`write_all`，它將使用任何剩餘數據重複調用`write`。如果`write`返回-1，則立即返回-1，除非`errno`是`EINTR`，在這種情況下重複最後一次`write`嘗試。您將需要使用指針運算。

````C
// 如果寫入失敗則返回 -1（除非 EINTR 在這種情況下它會調用 write
// 重複調用 write 直到所有 buffer 都被寫入
ssize_t write_all(int fd, const char *buf, size_t nbyte) {
  ssize_t nb = write(fd, buf, nbyte);
  return nb;
}
````

## Q 2.2
實現偵聽端口 2000 的多線程 TCP 服務器。在關閉連接並結束線程之前，每個線程應從客戶端文件描述符中讀取 128 個字節並將其回顯給客戶端。

## Q 2.3
實現一個UDP服務器監聽端口 2000。保留一個200字節的緩衝區。監聽到達的數據包。有效的數據包長度不超過200 字節，且以 4 字節開始 0x65 0x66 0x67 0x68。忽略無效的數據包。對於有效的數據包，將第5個字節的值作為無符號值加到運行的總數中，並打印到目前為止的總數。如果運行總數大於 255，則退出。
