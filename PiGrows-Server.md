## Installation

### Prérequis 

  - Ubuntu 16.04 LTS
  - Java 8
  - Tomcat 8.0.xx
  - Git  
  - Pigrows Source 
  - Apache maven 
  
### Installation Java 8 sur ubuntu
[source : https://tecadmin.net/install-oracle-java-8-ubuntu-via-ppa/#]

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java8-installer

Pour vérifier l'installation : 

    java -version

### Installation de maven
    
    cd /opt
    sudo wget http://apache.mindstudios.com/maven/maven-3/3.5.2/binaries/apache-maven-3.5.2-bin.tar.gz
    sudo tar -xvzf apache-maven-3.5.2-bin.tar.gz && rm -rf apache-maven-3.5.2-bin.tar.gz
    sudo ln -s /opt/apache-maven-3.5.2 maven
    sudo chown -R pigrows:users ./apache-maven-3.5.2
    .... TODO set the env ...

### Installation de tomcat
[source : https://poweruphosting.com/blog/install-tomcat-8-ubuntu/]

    sudo groupadd tomcat
    sudo useradd -s /bin/false -g tomcat -d /opt/apache-tomcat-8.0.47 tomcat
    cd /opt
    sudo wget http://wwwftp.ciril.fr/pub/apache/tomcat/tomcat-8/v8.0.47/bin/apache-tomcat-8.0.47.tar.gz
    sudo tar -xvzf apache-tomcat-8.0.47.tar.gz && rm -rf apache-tomcat-8.0.47.tar.gz
    cd apache-tomcat-8.0.47
    sudo chgrp -R tomcat conf/
    sudo chmod g+rwx conf/
    sudo chmod g+r conf/*
    sudo chmod -R g+rwx work/ logs/ temp/

Vérifier l'emplacement du jdk installé précédemment

    sudo update-alternatives --config java

Normalement "/usr/lib/jvm/java-8-oracle/jre" est le JAVAHOME

Editer un fichier de configuration tomcat

    sudo nano /etc/init/tomcat.conf

Si votre JAVAHOME est différent, modifier le contenu en fonction

    start on runlevel [2345]
    stop on runlevel [!2345]

    respawn
    respawn limit 10 5
    setuid tomcat
    setgid tomcat

    env PIGROWS_HOME=/home/pigrows/data
    env JAVA_HOME=/usr/lib/jvm/java-8-oracle/jre
    env CATALINA_HOME=/opt/apache-tomcat-8.0.47
    env JAVA_OPTS="-Djava.awt.headless=true -Djava.security.egd=file:/dev/./urandom"
    env CATALINA_OPTS="-Xms512M -Xmx1024M -server -XX:+UseParallelGC"

    exec $CATALINA_HOME/bin/catalina.sh run

    post-stop script

    rm -rf $CATALINA_HOME/temp/*

    end script

Recharger la configuration 

    sudo initctl reload-configuration

Démarrer tomcat 

    sudo initctl start tomcat

Vérifier que tomcat fonctionne sur l'url http://localhost:8080

### Configuration de SSL (certificat autosigné)
[source : http://www.mkyong.com/tomcat/how-to-configure-tomcat-to-support-ssl-or-https/]

    cd /opt/apache-tomcat-8.0.47/bin
    sudo keytool -genkey -alias pigrows -keyalg RSA -keystore /opt/apache-tomcat-8.0.47/bin/keystore
    
Mémoriser le mot de passe puis éditer le fichier de configuration de tomcat

    sudo nano /opt/apache-tomcat-8.0.47/conf/server.xml

Localiser la partie concernant la configuration du connecteur avec le port 8443 et ajouter les informations liées au keystore

    //...
    <!-- Define a SSL HTTP/1.1 Connector on port 8443
        This connector uses the JSSE configuration, when using APR, the
        connector should be using the OpenSSL style configuration
        described in the APR documentation -->

    <Connector port="8443" protocol="HTTP/1.1" SSLEnabled="true"
              maxThreads="150" scheme="https" secure="true"
              clientAuth="false" sslProtocol="TLS"
	       keystoreFile="/opt/apache-tomcat-8.0.47/bin/keystore"
	       keystorePass="changeme" />
    //...

Redémarrer tomcat et tester l'accès à l'url http://localhost:8443

Afin de ne pas utiliser de server reverse proxy, il est possible de faire tourner tomcat directement sur les ports 80 et 443. 

