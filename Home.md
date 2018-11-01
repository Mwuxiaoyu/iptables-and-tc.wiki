![](https://github.com/Mwuxiaoyu/ChinaTelcom-Elink/raw/master/tc.png)  
### 一.首先是iptables规则给数据包打上mangle  
```shell
-A QOS_FORWARD -i br0 -m iprange --src-range 192.168.3.100-192.168.3.121 -j MARK --set-xmark 0x6/0xffffffff
-A QOS_FORWARD -o br0 -m iprange --dst-range 192.168.3.100-192.168.3.121 -j MARK --set-xmark 0x5/0xffffffff
``` 
### 二.tc命令创建过滤器（根据打上的mark过滤分类）
```shell
# tc filter show dev imq1
filter parent 2: protocol all pref 1 fw 
filter parent 2: protocol all pref 1 fw handle 0x6 classid 2:201 
# 
# tc filter show dev imq0
filter parent 5: protocol all pref 1 fw 
filter parent 5: protocol all pref 1 fw handle 0x5 classid 5:501  
``` 
### 三. tc命令根据过滤器分类去设置流量限速  
```shell
# tc class show dev imq0 
class htb 5:501 parent 5:1 leaf 5501: prio 2 rate 1000bit ceil 22000bit burst 8005b cburst 8134b 
class htb 5:1 root rate 102400Kbit ceil 102400Kbit burst 647987b cburst 647987b 
class htb 5:2 parent 5:1 leaf 502: prio 7 rate 1000bit ceil 102400Kbit burst 8005b cburst 647987b 
# 
# 
# tc class show dev imq1
class htb 2:1 root rate 102400Kbit ceil 102400Kbit burst 647987b cburst 647987b 
class htb 2:2 parent 2:1 leaf 202: prio 7 rate 1000bit ceil 102400Kbit burst 8005b cburst 647987b 
class htb 2:201 parent 2:1 leaf 2201: prio 2 rate 1000bit ceil 11000bit burst 8005b cburst 8064b 
```