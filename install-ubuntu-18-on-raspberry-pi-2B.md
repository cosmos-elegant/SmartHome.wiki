# How to install ubuntu 18 on raspberry pi 2B?  
## 1, download ubuntu image [download ubuntu](http://cdimage.ubuntu.com/ubuntu/releases/18.04/release/ubuntu-18.04.2-preinstalled-server-armhf+raspi2.img.xz)  
## 2, use writing tool [balenaEtcher](https://www.balena.io/etcher/)  
## 3, first boot  
the first boot needs a working ethernet connection. the login user name and password is ubuntu.  
## 4, add PPAs   
sudo add-apt-repository ppa:ubuntu-raspi2/ppa  
sudo apt-get update    
## Further/updated Raspberry Pi packages can be found in the Ubuntu Pi Flavour Maker PPA. Many of these packages rely on the user being a member of groups:  
sudo groupadd -f --system gpio  
sudo groupadd -f --system i2c  
sudo groupadd -f --system input  
sudo groupadd -f --system spi  
## 5, install xubuntu desktop    
sudo apt-get install xubuntu-desktop   
    

