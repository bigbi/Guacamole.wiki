All my research is on www.otahal.16mb.com

<p>
Virtualbox - ready<br />
VNC server - ready<br />
Tomcat 6 - ready<br />
Client - ready<br />
Guacamole server install - ready
</p>

<p>
<h6>Client setup:</h6>
Tomcat install:<br />
apt-get install tomcat6 tightvncserver gcc make xterm<br />
Where to download guacamole client:<br />
<a href="http://sourceforge.net/projects/guacamole/files/current/binary/">Download</a>
Guacamole 0.9.8 in my case.<br />
move file guacamole.war to tomcat6/webapps<br />
# mv guacamole-0.9.3.war /var/lib/tomcat6/webapps/<br />
open browser and go to  http://localhost:8080/guacamole<br />
new folder will be deployed in /var/lib/tomcat6/webapps/<br />
something like this will show up:

</p>