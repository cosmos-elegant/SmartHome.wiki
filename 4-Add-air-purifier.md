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
## Add some function to above control panel    
<pre> automation:  
  - alias: xiaomi_ap_get_mode  
    initial_state: true  
#    hide_entity: ture  
    trigger:  
      - platform: numeric_state  
        entity_id: fan.air_purifier  
        value_template: '{{ state.attributes.motor_speed }}'  
        above: 0  
      - platform: template  
        value_template: "{% if is_state('fan.air_purifier', 'on') %}true{% endif %}"  
      - platform: template  
        value_template: "{% if is_state('fan.air_purifier', 'off') %}true{% endif %}"   
      - platform: template  
        value_template: "{% if is_state_attr('fan.air_purifier', 'mode', 'auto') %}true{% endif %}"  
      - platform: template  
        value_template: "{% if is_state_attr('fan.air_purifier', 'mode', 'silent') %}true{% endif %}"  
      - platform: template  
        value_template: "{% if is_state_attr('fan.air_purifier', 'mode', 'favorite') %}true{% endif %}"  
    action:   
      service: input_select.select_option  
      data_template:  
        entity_id: input_select.xiaomi_ap_mode  
        option: >  
          {% if states.fan.air_purifier.attributes.mode == "auto" %}Auto  
          {% elif states.fan.air_purifier.attributes.mode == "silent" %}Silent  
          {% elif states.fan.air_purifier.attributes.mode == "favorite" %}Favourite  
          {% endif %}  
    
  - alias: xiaomi_ap_set_mode  
    initial_state: true   
#    hide_entity: true  
    trigger:  
      platform: state  
      entity_id: input_select.xiaomi_ap_mode  
    action:  
      service: fan.turn_on  
      data_template:  
        entity_id: fan.air_purifier  
        speed: >  
          {% if states.input_select.xiaomi_ap_mode.state == "Auto" %}Auto  
          {% elif states.input_select.xiaomi_ap_mode.state == "Silent" %}Silent  
          {% elif states.input_select.xiaomi_ap_mode.state == "Favourite" %}Favorite  
          {% endif %}    
</pre>   

## Add the air purifier card   
![](https://github.com/cosmos-elegant/pic/blob/master/Screenshot%20from%202019-07-17%2016-46-08.png)  
we add a card so,we can see more things now.  
  
### 1 add aqi/temp/humid to sensor and show on ui     
<pre> 
 - platform: template  
    sensors:  
      xiaomi_ap_aqi:  
        friendly_name: 客厅空气质量  
        value_template: "{{ states.fan.kong_qi_jing_hua_qi.attributes.aqi }}"  
        unit_of_measurement: 'AQI' 
      xiaomi_ap_temp:  
        friendly_name: 客厅温度  
        value_template: "{{ states.fan.kong_qi_jing_hua_qi.attributes.temperature }}"  
        unit_of_measurement: '°C'  
      xiaomi_ap_humid:  
        friendly_name: 客厅湿度  
        value_template: "{{ states.fan.kong_qi_jing_hua_qi.attributes.humidity }}"  
        unit_of_measurement: '%'  
</pre>  
### 2 make a air purifier card  
<pre>  
      - sensor.xiaomi_ap_aqi  
      - sensor.xiaomi_ap_temp  
      - sensor.xiaomi_ap_humid   
</pre> 
Do these things you can add aqi/temp/humid to the air purifier card.
  
