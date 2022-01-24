A syslog server is created via running the rsyslog process with systemctl. For this to work, port 514 needs to be open permanently for UDP and TCP. Once open, in the /etc/rsyslog.conf file, the "Provides UDP/TCP syslog reception" lines underneath need to be uncommented. </br>
</br>
`# firewall-cmd --zone=public --add-port=514/udp --permanent` </br>
`# firewall-cmd --zone=public --add-port=514/tcp --permanent` </br>
`# firewall-cmd --reload` </br>

You can check to see if rsyslog is listening appropriately to these ports </br>
</br>
`# sudo netstat -tupan | grep 514`</br>
Rsyslog has to be setup on both the computers. </br>
Create the following file: /etc/rsyslog.d/sec350.conf and restart rsyslog on web01 </br>
`user notice@[ip]`


the line in sec350.conf means: user=syslog facility notice=syslog priority @=UDP, @@ means TCP, so we are only going to send UDP 172.16.50.5=Remote Syslog Server

