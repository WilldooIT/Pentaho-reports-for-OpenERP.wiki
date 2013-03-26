# 1 - Install java

sudo apt-get install openjdk-6-jre

# 2 - download apache-tomcat from:

http://apache-mirror.telesys.org.ua/tomcat/tomcat-6/v6.0.36/bin/apache-tomcat-6.0.36.tar.gz

Can use command:

wget http://apache-mirror.telesys.org.ua/tomcat/tomcat-6/v6.0.36/bin/apache-tomcat-6.0.36.tar.gz

# 3 – unpack tomcat server:

tar -xzf apache-tomcat-6.0.36.tar.gz

# 4 – open folder:

vim apache-tomcat-6.0.36/conf/ server.xml

# 5 – change tomcat ports:

find lines:
a) <Server port="8005" shutdown="SHUTDOWN"> change to <Server port="8015" shutdown="SHUTDOWN">
b) <Connector URIEncoding="UTF-8" port="8080" protocol="HTTP/1.1"
connectionTimeout="20000"
redirectPort="8443" />
change to <Connector URIEncoding="UTF-8" port="8085" protocol="HTTP/1.1"
connectionTimeout="20000"
redirectPort="8453" />
c) <Connector URIEncoding="UTF-8" port="8009" protocol="AJP/1.3" redirectPort="8443" /> change to <Connector
URIEncoding="UTF-8" port="8019" protocol="AJP/1.3" redirectPort="8443" />

# 6 – install apache libraries:

sudo apt-get install ant
sudo apt-get install ivy

# 9 – get java_server

download from github: https://github.com/WillowIT/Pentaho-reports-for-OpenERP/tree/master/java_server

# 10 - copy java_server files to opt/java_server directory

cp --parents -r java_server/* /opt/openerp/

# 11 - change postgresql version:

vim ivy.xml

and find lines:

a) <dependency org="postgresql" name="postgresql" rev="8.3-901.jdbc3" conf="runtime -> master(*)"/>

change

<dependency org="postgresql" name="postgresql" rev="9.1-902.jdbc4" conf="runtime -> master(*)"/>

# 12 – compile java libraries in java folder:

ant -lib /usr/share/java/ war

1) ant -v -lib /usr/share/java;/usr/include/classpath war

2) ant -lib /usr/share/java/ war

# 13 - when successful copy it over to /opt/openerp/apache-tomcat/webapps

cp -r build/jar/pentaho-reports-for-openerp.war /opt/openerp/apache-tomcat-6.0.36/webapps

# 14 – stop and restart tomcat

cd ../apache-tomcat-6.0.36/bin
sudo ./shutdown.sh
sudo ./startup.sh

# 15 – openerp config:

install pentaho_reports module
go to Settings > Configuration > LowLevel Objects > System Parameters and change pentaho port to 8085

# 16 – start pentaho automatically:

vim pentaho
#paste shell script
:wq
sudo cp pentaho /etc/init.d
sudo chmod +x /etc/init.d/pentaho
sudo update-rc.d pentaho defaults