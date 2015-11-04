All my research is on www.otahal.16mb.com

<p>Virtualbox - ready</p>
<p>VNC server - ready</p>
<p>Tomcat 6 - ready</p>
<p>Client - ready</p>
<p>Guacamole server install - ready</p>

Client setup:
Tomcat install:
apt-get install tomcat6 tightvncserver gcc make xterm
Where to download guacamole client:
<a href="http://sourceforge.net/projects/guacamole/files/current/binary/">Download</a>
Guacamole 0.9.8 in my case.
move file guacamole.war to tomcat6/webapps
# mv guacamole-0.9.3.war /var/lib/tomcat6/webapps/