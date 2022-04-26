Hi,

I was trying to extent my Domoticz setup and found a php
script that acts as an interface between Domoticz and IFTTT.
In onder to get an active script it needs a webserver that
includes php services. This is where Apache really started.

![](https://hackster.imgix.net/uploads/attachments/1030767/_rZjhVrhP3C.blob?auto=compress%2Cformat&w=900&h=675&fit=min)

So the first step is to update _apt_ with ;
* `sudo apt update`

You should see something like this ;
[hr]
![]![-](http://home.planet.nl/~loon0781/extra/pi1.jpg)

The second step is to really install the apache2 server with ;
* `sudo apt install apache2 -y`

One can verify the installation by going to the directory that holds the main HTML file that are going to be visable. So :

* `cd /var/www/html`
* `ls -al`

You should see something like this ;

![](http://home.planet.nl/~loon0781/extra/pi4.jpg)

The next steps are really about the problem that I had and it's about the access to the files in /var
There is a text in the index file that points to this problem ;
> By default, Debian does not allow access through the web browser to any file apart of those located in /var/www, public_html directories (when enabled) and /usr/share (for web applications).

So start by typing the next command :
* `sudo chown pi: index.html`

After that I used :
* `sudo chown pi /var/www`

The page that I used implied that I had access to the directory but I wasn't able to copy the script via the file-maneger. ( permission error )

So the trick was to use the following command ;
* `sudo -s`

You should see something like this ;
![](http://home.planet.nl/~loon0781/extra/pi5.jpg)

And ;

* `gksudo pcmanfm`

This opens a different file-manager and that came be used to copy files later.

> By default, Apache puts a HTML file in the previous mentioned web folder. This default web page is served at a certain IP number. 

You can find this IP by using the next command in root mode :

* `ifconfig`

After that I closed and restarted the command prompt and continued  with the other php files ;

* `sudo apt install php libapache2-mod-php -y`





