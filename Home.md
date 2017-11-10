Welcome to the Onepiece wiki!

**JPY2HKD**
* Flask + bootstrap project
* Convert amount from JPY to HKD
* Component:
  * forex-python 

**Raspberry Pi**
* small single board computers
* latest version is Raspberry Pi 3 Model B
  * CPU:1.2 GHz 64-bit quad-core ARM Cortex-A53
  * Architecture:ARMv8-A (64/32-bit)
  * Memory:1 GB

**Installation**
* Install the NOOBS (New Out Of Box Software)
  * Follow the guide below to install Raspberry Pi https://www.raspberrypi.org/learning/software-guide/
  * Download the NOOBS from https://www.raspberrypi.org/downloads/noobs/
  * Format the SD class from https://www.raspberrypi.org/learning/software-guide/quickstart/
  * Unzip the NOOBS_v2_4_4.zip and copy the files inside the NOOBS_v2_4_4 folder to SD card

**Start the box** 
* Connect the HDMI, Keyboard, Mouse, LAN and Power Adapter
* Install the Raspbian as OS
* Enable the ssh

**Update the Raspbian**
* sudo apt-get -y update
* sudo apt-get -y upgrade
* sudo apt-get -y install tightvncserver

**tightvncserver**
* start the tightvncserver
  * >tightvncerver
* Stop the tightvncserver
  * >tightvncserver -kill :1
* Set the vnc server password
  * >vncpasswd
* Connect form mac
  * command+k
  * vnc://192.168.31.168:5901

**Link**
* https://www.raspberrypi.org/


**django**
* Python web framework
* Reference http://dokelung-blog.logdown.com/posts/220283-django-note-2-views-and-urls

**HttpBin**
* What is it?
  * https://www.kennethreitz.org/essays/httpbin
* query cookies
  * http://httpbin.org/cookies/
* set cookies
  * http://httpbin.org/cookies/set?name=jw&date=30Oct
* delete cookie
  * http://httpbin.org/cookies/delete?date=
* Codenvy
  * online cloud editor