Hi,

I was trying to extent my Domoticz setup and found a php
script that acts as an interface between Domoticz and IFTTT.
In onder to get an active script it needs a webserver that
includes php services. This is where Apache really started.

So the first step is to update _apt_ with ;
* `sudo apt update`



The second step is to really install the apache2 server with ;
* `sudo apt install apache2 -y`




This instruction was used : https://www.raspberrypi.org/forums/viewtopic.php?t=22068

So try
* sudo -s
* gksudo pcmanfm
