## Great! You are going to install Installation!

# Debian / Ubuntu
### Stable
```
sudo su
cd /
```
Downloading Updates
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get dist-upgrade
sudo apt-get install build-essential
```
Downloading Mod_PageSpeed
```
wget https://dl-ssl.google.com/dl/linux/direct/mod-pagespeed-stable_current_amd64.deb
sudo dpkg -i mod-pagespeed-*.deb
sudo apt-get -f install
sudo apt-get update
sudo apt-get upgrade
service apache2 restart
```
### Changing to beta
```
sudo apt-get install mod-pagespeed-beta
service apache2 restart
```
---
---
---

# CentOS / Fedora
### Stable
```
sudo su
cd /
```
Downloading Updates
```
sudo yum update
sudo yum upgrade
sudo yum dist-upgrade
sudo yum install build-essential
```
Downloading Mod_PageSpeed
```
wget https://dl-ssl.google.com/dl/linux/direct/mod-pagespeed-stable_current_x86_64.rpm
sudo yum install at  # if you do not already have 'at' installed
sudo rpm -U mod-pagespeed-*.rpm
sudo yum update mod-pagespeed-beta  # Or mod-pagespeed-stable
sudo /etc/init.d/httpd restart
```
### Changing to beta
```
sudo yum install mod-pagespeed-beta
sudo /etc/init.d/httpd restart
```