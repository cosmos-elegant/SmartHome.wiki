## Add air purifier   
 <pre>#add xiaomi air purifier  
fan:  
  - platform: xiaomi_miio  
    host: 192.168.2.56  
    token: XXXXXXXXXXXXXXXXXXXXXX   
    name: air purifier  
    model: zhimi.airpurifier.v6    
</pre>   
## Make a control panel       
<pre>#add menu  
input_select:  
  xiaomi_ap_mode:  
    name: mode   
    icon: mdi:fan  
    options:   
      - "Auto"  
      - "Sleep"  
      - "Favourite"      
</pre>  
 
 
