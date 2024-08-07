# Installation from Source

This installation is tested with Ubuntu Server 18.04

# Requirements installation
Java 8 & Apache and Maven
``` bash
sudo apt-get update
sudo apt-get install maven apache2 mysql-server git
```
# Oracle Java JDK-8
Download jdk-8u201-linux-x64.tar.gz from the [Oracle Archiev](https://www.oracle.com/technetwork/java/javase/downloads/java-archive-javase8-2177648.html) and put it into /opt/

``` bash
cd /opt
tar xfz jdk-8u201-linux-x64.tar.gz
chown root:root -R jdk1.8.0_201
sudo update-alternatives --install "/usr/bin/java" "java" "/opt/jdk1.8.0_201/bin/java" 1
sudo update-alternatives --set "java" "/opt/jdk1.8.0_201/bin/java"
```

Install Libreoffice for Reporting.
``` bash
sudo apt install libreoffice 
```

Set the MySQL root password
``` bash
sudo mysql_secure_installation
```

## MySQL Settings
Create the database and user.

``` bash
sudo mysql
mysql> SET @@global.time_zone='+00:00';
mysql> create database jevis;
mysql> use jevis;
mysql> CREATE USER 'jevis'@'%' IDENTIFIED BY 'IhrPasswort';
mysql> GRANT ALL PRIVILEGES ON jevis.* TO 'jevis'@'%';
mysql> FLUSH PRIVILEGES;
```

## JEVisCore Download

Clone and Build as jevis user in his home directory
``` bash
cd  
git clone https://github.com/OpenJEVis/jevis.git
cd jevis
```

## Configuration

Update the password for the jevis mysql user in in config file of the mysql sub project. 
``` bash
nano mysqldb/pom.xml

set \<database.usersname> and \<database.password>

```
Install the Database
``` bash
cd mysqldb
mvn compile flyway:migrate
```

## Compile JEVisCore

``` bash
cd ~/jevis
mvn clean install
```

## JEVis environment setting
Copy and edit the jevis environment file.
``` bash
sudo mkdir /etc/jevis/
sudo cp ~/jevis/var/templates/jevis.env /etc/jevis/
```

Add the environment file the the ~/.profile
``` bash
nano ~/.profile

(add)
source /etc/jevis/jevis.env
```

Re login or manually load the environment file
``` bash
source /home/jevis/jevis/etc/jevis.env
```

## JEVis Configuration
Templates for the configuration file can be found in ${JEVIS_HOME/etc}
Copy all configuration file templates into the ${JEVIS_HOME}/etc/ folder.
``` bash
cp $JEVIS_TEMPLATE/webservice.xml ${JEVIS_HOME}/etc/ 
cp $JEVIS_TEMPLATE/jevis.xml ${JEVIS_HOME}/etc/
```

Customize the JEWebservice configuration settings in webservice.xml . 
* Set the \<password> under \<datasource> to match your jevis user password.
* Set the \<uri> under \<webservice> to match your server Domain:Port settings. For example "http://192.168.1.127:8000/"
* Set the \<jeccversion> under \<webservice> to match the current JEVis Control Center version
``` bash
nano ${JEVIS_HOME}/etc/webservice.xml
```

Customize the Services configuration settings in jevis.xml . 
* Set \<host> to the same setting as the \<uri> in the webservice.xml
* Set the \<authentication> - \<jevispass> to the password you plant to use for the user. NOTE: the password is not yet set but we will do it in an later step.
``` bash
nano ${JEVIS_HOME}/etc/jevis.xml
```
 
# Webservice deamon installation
if webservice is running on port 443:
``` bash
sudo setcap CAP_NET_BIND_SERVICE=+eip /opt/jdk1.8.0_201/bin/java
```
Add libjli to the trusted shared libarys
``` bash
sudo nano /etc/ld.so.conf.d/java.conf
(add)                     
/opt/jdk1.8.0_201/lib/amd64/jli
/opt/jdk1.8.0_201/jre/lib/amd64/jli
```


Copy the jewebservice.service template into systemd
``` bash
sudo cp $JEVIS_TEMPLATE/jewebservice.service /etc/systemd/system/jewebservice.service
sudo systemctl enable jewebservice.service 
sudo systemctl daemon-reload
sudo systemctl start jewebservice.service 
```
# Cronjobs
Edit Cronjobs
``` bash
sudo crontab -e
```
add the follwing lines:
``` bash
0       5       *       *       *       systemctl stop jestatus.service
0       5       *       *       *       systemctl stop jereport.service
0       5       *       *       *       systemctl stop jecalc.service
0       5       *       *       *       systemctl stop jedataprocessor.service
0       5       *       *       *       systemctl stop jealarm.service
0       5       *       *       *       systemctl stop jedatacollector.service
0       5       *       *       *       systemctl stop jenotifier
0       5       *       *       *       systemctl stop jewebservice.service

15      5       *       *       *       systemctl restart jewebservice.service
16      5       *       *       *       systemctl restart jedatacollector.service
20      5       *       *       *       systemctl restart jedataprocessor.service
22      5       *       *       *       systemctl restart jecalc.service
24      5       *       *       *       systemctl restart jenotifier.service
25      5       *       *       *       systemctl restart jealarm.service
30      5       *       *       *       systemctl restart jereport.service
0       6       *       *       *       systemctl restart jestatus.service

0       0       *       *       0       > /home/jevis/jevis/var/log/jewebservice.log
0       0       *       *       0       > /home/jevis/jevis/var/log/jedatacollector.log
0       0       *       *       0       > /home/jevis/jevis/var/log/jedataprocessor.log
0       0       *       *       0       > /home/jevis/jevis/var/log/jecalc.log
0       0       *       *       0       > /home/jevis/jevis/var/log/jereport.log
0       0       *       *       0       > /home/jevis/jevis/var/log/jealarm.log
0       0       *       *       0       > /home/jevis/jevis/var/log/jestatus.log
0       0       *       *       0       > /home/jevis/jevis/var/log/jenotifier.log
```


# Webpage and Webstart

(Optional)Create an signed Control Center. Set the jevis server and password parameters 
``` bash
cd ~/jevis
keytool -genkey -alias jevis \
    -deststoretype pkcs12 -keysize 4096 \
    -keyalg RSA -keystore etc/keystore.jks \
    -dname "CN=JEVis, OU=OpenJEVis, O=, L=, S=, C=DE" \
    -storepass password -keypass password
cd JEVisControlCenter/ 
mvn clean install -Dskipjnlp=install -Dstore.password=password -Dkey.password=password -Djevisserver=10.1.1.85
```

