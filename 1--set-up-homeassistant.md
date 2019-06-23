# Operation environment  
ubuntu 18.04  
python 3.6 
  
# install ha 
## 0，INSTALL SOME DEPENDENCIES   
$ sudo apt-get update   
$ sudo apt-get upgrade   
$ sudo apt-get install python3-pip python3-dev   
$ sudo pip3 install --upgrade virtualenv  
 
## 1，CREATE A HOME ASSISTANT USER & GROUP  
$ sudo adduser --system homeassistant   
$ sudo addgroup homeassistant   
  
## 2，CREATE A DIRECTORY FOR HOME ASSISTANT  
$ sudo mkdir /srv/homeassistant  
$ sudo chown homeassistant:homeassistant /srv/homeassistant  
  
## 3，BECOME THE NEW USER  
$ sudo su -s /bin/bash homeassistant  
  
## 4，SET UP THE VIRTUALENV  
$ virtualenv -p python3 /srv/homeassistant  
  
## 5，ACTIVATE THE VIRTUALENV  
$ source /srv/homeassistant/bin/activate  
  
## 6，INSTALL HOME ASSISTANT  
(homeassistant)$ pip3 install --upgrade homeassistant  
  
## 7，RUN HOME ASSISTANT   
hass   
  
## UPGRADING HOME ASSISTANT  
Upgrading Home Assistant is simple, just repeat steps 3, 5 and 6.  
 
## success  
![](https://github.com/cosmos-elegant/pic/blob/master/Screenshot%20from%202019-06-23%2015-22-43.png)  
  
![](https://github.com/cosmos-elegant/pic/blob/master/Screenshot%20from%202019-06-23%2015-16-48.png)  
  
## STARTING HOME ASSISTANT ON BOOT  
sudo nano /etc/systemd/system/home-assistant@homeassistant.service  

[Unit]  
Description=Home Assistant  
After=network-online.target  

[Service]  
Type=simple  
User=%i  
ExecStart=/srv/homeassistant/bin/hass -c "/home/homeassistant/.homeassistant"  

[Install]  

WantedBy=multi-user.target  

