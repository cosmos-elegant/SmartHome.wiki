## 1 Add xiaomi gateway and group card  
Edit configuration.yaml 
<pre><font color="#06989A">#add xiaomi gateway</font>  
xiaomi_aqara:  
  gateways:  
    - mac: 286c078xxxxx  
      key: 1jllxxxksexxxxxx  
  
<font color="#06989A">#add group</font>  
group:  
  living_room:  
    name: living room  
    entities:  
      - light.gateway_light_286c0788b4c4  #网关灯  
      - switch.wall_switch_158d00013f83df #走廊灯  
      - switch.wall_switch_158d00013f845e #水晶灯  
      - switch.wall_switch_158d00013e6b4f #吊灯  
<font color="#06989A">#      - switch.bei_yang_tai_qu_nuan_qi #鱼缸灯</font>  
      - switch.plug_158d000153de1f #充电插座  
  kitchen_room:  
    name: kitchen room  
    entities:  
      - switch.wall_switch_left_158d0002234aaf #kitchen light belt 
      - switch.wall_switch_right_158d0002234aaf #kitchen lamp 
  
</pre>  
  
## 2 Download mobile phone app  
![](https://github.com/cosmos-elegant/pic/blob/master/IMG_1822.PNG) 