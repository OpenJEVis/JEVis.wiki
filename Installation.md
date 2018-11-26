# Installation from Source

This installation is tested with Ubuntu Server 18.04

# Requirements installation
Java 8 & Apache and Maven
``` bash
apt-get install -y python-software-properties
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer maven apache2
```

My-SQL
``` bash
sudo apt install mysql-server
sudo mysql_secure_installation
```

## MySQL Settings
Create the database and user.

``` bash
sudo mysql
mysql> create database jevis;
mysql> use jevis;
mysql> grant all on jevis.* to jevis@localhost identified by 'jevispw';
```

## JEVisCore Download

Clone and Build as jevis user in his home directory
``` bash
cd  
git clone https://github.com/OpenJEVis/jevis.git
cd jevis
mvn package
```

## Configuration

Update the password for the jevis mysql user in in config file of the mysql sub project. 
``` bash
nano mysql/pom.xml

set <database.usersname> and <database.password>

```
Install the Database
``` bash
mvn compile flyway:migrate
```

## Compile JEVisCore

``` bash
cd ~/jevis
mvn clean install
```

(Optional)Create an signed Control Center. Set the jevisserver and password parameters 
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

## JEVis environment
Copy and edit the jevis envirment file.
``` bash
cp ~/jevis/var/templates/jevis.env ~/jevis/etc/
```

Add the envirement file the the ~/.profile
``` bash
nano ~/.profile

(add)
source /home/jevis/jevis/etc/jevis.env
```

Re login or manually load the environment file
``` bash
source /home/jevis/jevis/etc/jevis.env
```

## JEVis Configuration
Templates for the configuration file can be foun in ${JEVIS_HOME/etc}
Copy and edit all configuration file to match your settings.
``` bash
cp $JEVIS_TEMPLATE/webservice.xml ${JEVIS_HOME}/etc/webservice.xml 
cp $JEVIS_TEMPLATE/jevis.xml ${JEVIS_HOME}/etc/
cp $JEVIS_TEMPLATE/jevis.conf ${JEVIS_HOME}/etc/

nano ${JEVIS_HOME}/etc/webservice.xml
nano ${JEVIS_HOME}/etc/jevis.xml
nano ${JEVIS_HOME}/etc/jevis.conf
```
 
# Webservice installation

Copy the jewebservice.service template into systemd
``` bash
sudo cp $JEVIS_TEMPLATE/jewebservice.service /etc/systemd/system/jewebservice.service
sudo systemctl enable jewebservice.service 
sudo systemctl daemon-reload
sudo systemctl start jewebservice.service 
```
