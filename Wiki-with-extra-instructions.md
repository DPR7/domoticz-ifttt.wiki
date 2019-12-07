Hi,

I was trying to extent my Domoticz setup and found a php
script that acts as an interface between Domoticz and IFTTT.
In onder to get an active script it needs a webserver that
includes php services. This is where Apache really started.

So the first step is to update _apt_ with ;
* `sudo apt update`

You should see something like this ;
![](http://home.planet.nl/~loon0781/extra/pi1.jpg)

The second step is to really install the apache2 server with ;
* `sudo apt install apache2 -y`

One can verify the installation by going to the directory that holds the main HTML files that are going to be visable. So :

* `cd /var/www/html`
* `ls -al`

You should see something like this ;
![](http://home.planet.nl/~loon0781/extra/pi2.jpg)

This instruction was used : https://www.raspberrypi.org/forums/viewtopic.php?t=22068

So try
* sudo -s
* gksudo pcmanfm
