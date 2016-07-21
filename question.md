
1.在「你所不知道的C語言：指標篇」中提到 很多人誤認在 C 語言程式中，(int) 7 和 (float) 7.0 是等價的，其實以資料表示的角度來看，這兩者截然不同，前者對應到二進位的 "111"，而後者以 IEEE 754 表示則大異於 "111"
* 那 (char) BEL 呢？因為在 c call-by-value 的世界觀當中一切都是是以數值表示的  ， (char) BEL 會不會反而等價於 (int) 7

2.在 mac 版本的 gdb 中必須要獲得授權，才能運作，不然系統會跳出

`` Unable to find Mach task port for process-id 28885: (os/kern) failure (0x5).
 (please check gdb is codesigned - see taskgated(8))``

在其他 linux 系統並沒有此類問題，這表示 gdb 在其他 unix 系統中下載後會直接獲得這樣的權限嗎？

3.承上，那 gdb 有可能以此成為滲透測試或攻擊系統的工具嗎？

他能做到的操作實在太多了，直接以測試程式 dump 出系統資料甚至直接操作感覺都難不倒他。如果這樣還有什麼這類可能的攻擊應用方式呢?

如果如上述，系統有什麼防堵方式呢？我們工程師又能做何種防堵操作呢？




