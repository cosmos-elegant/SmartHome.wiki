# more things you can know if you watch the" 1 set up home assistant[1 set up home assistant](https://github.com/cosmos-elegant/SmartHome/wiki/1--set-up-homeassistant) "  
## 0)INSTALL SOME DEPENDENCIES  
<pre>  
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install python3-pip python3-dev
$ sudo pip3 install --upgrade virtualenv  
</pre>   
## 1)CREATE A HOME ASSISTANT USER & GROUP
$ sudo adduser --system homeassistant
$ sudo addgroup homeassistant

## 2)CREATE A DIRECTORY FOR HOME ASSISTANT
$ sudo mkdir /srv/homeassistant
$ sudo chown homeassistant:homeassistant /srv/homeassistant

## 3)BECOME THE NEW USER
$ sudo su -s /bin/bash homeassistant

## 4)SET UP THE VIRTUALENV
$ virtualenv -p python3 /srv/homeassistant

## 5)ACTIVATE THE VIRTUALENV
$ source /srv/homeassistant/bin/activate

## 6)INSTALL HOME ASSISTANT
(homeassistant)$ pip3 install --upgrade homeassistant

## 7)RUN HOME ASSISTANT
hass

UPGRADING HOME ASSISTANT
Upgrading Home Assistant is simple, just repeat steps 3, 5 and 6.  
