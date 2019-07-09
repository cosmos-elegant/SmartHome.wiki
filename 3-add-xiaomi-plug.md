## Edit configuration.yaml   
<pre>switch:  
  - platform: xiaomi_miio  
    name: Aquarium lamp  
    host: 192.168.2.115  
    token: xxx5792e6dxxxxxxx49c6086dab9bcxxx   
</pre>  
## Add aquarium lamp to living room     
<pre>group:  
  living_room:  
    name: living room  
    entities:  
      - light.gateway_light_286c0788b4c4   
      - switch.wall_switch_158d00013f83df  
      - switch.wall_switch_158d00013f845e  
      - switch.wall_switch_158d00013e6b4f  
<font color="#06989A">#      - switch.bei_yang_tai_qu_nuan_qi </font>  
      - switch.aquarium_lamp  
      - switch.plug_158d000153de1f   
</pre>  
## Add others    
south balcony fan/range hoods/power amplifier    
    
