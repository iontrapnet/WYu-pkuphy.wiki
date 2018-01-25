12月第一周周报


想要做一个具有高频率（40--50M），高电压输出（10^2--10^3V），低功耗（~mW），体积较小的电路。作为RF。
![circus](https://github.com/iontrapnet/WYu-pkuphy/blob/master/blatt%20circus.png)
1、阻抗匹配问题。（matching network）

2、直流接地的问题

3、谐振部分（电感Q值问题）

4、divider（测量方法）

具体细节：
元件选择

温度特性&频率特性

SMD 云母电容  Conrnell Dubilier Electronics

适宜射频，耐高压，4~300K稳定 （云母or陶瓷电容）

D1 was chosen to be 5 pF (part no. MC08CD050D-F)D2 was chosen to be 1 nF (part no. MC22FD102J-F)
L：API Delevan 5022-123J

matching network 5-45pf sprague-goodman GXE45000

具体问题：

机械调节

pcb板的走线

与trap的连接


一些验证性结论：

高频高压不可兼得

主要的损耗由电感产生


