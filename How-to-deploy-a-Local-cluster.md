**Installation HDP 2.5.3** 

On décrit ici une installation sans connexion internet.
Des packages auront néanmoins du être récupérés en amont ( ils sont précisés dans la suite )

**Environnement:**

1 VM Centos 6.7 ( serveur « edge » )<br>
adminnode.lenglet.fr

2 VM Centos 6.7 ( serveurs « master »)<br>

masternode1.lenglet.fr<br>
masternode2.lenglet.fr<br>

3 VM Centos 6.7 ( serveurs « slave »)<br>

datanode1.lenglet.fr<br>
datanode2.lenglet.fr<br>
datanode3.lenglet.fr<br>   

**Pré-requis:**<br>

**Outils(sur chaque host):**<br>

yum,  rpm,  scp, curl, unzip,  tar,  wget,  OpenSSL (v1.01, build 16 or later) , python v2.6

**Java(sur chaque host ):**<br>

Oracle JDK 1.7 64-bit (minimum JDK 1.7_67)

**Yum local (sur chaque host)**<br>

**Avoir à minima déjà récupéré :**<br>

tar.gz  « ambari », «  HDP » et « HDP-UTILS »<br>


http://public-repo-1.hortonworks.com/ambari/centos6/2.x/updates/2.4.2.0/ambari-2.4.2.0-centos6.tar.gz<br>
http://public-repo-1.hortonworks.com/HDP/centos6/2.x/updates/2.5.3.0/HDP-2.5.3.0-centos6-rpm.tar.gz<br>
http://public-repo-1.hortonworks.com/HDP-UTILS-1.1.0.21/repos/centos6/HDP-UTILS-1.1.0.21-centos6.tar.gz<br>

et aussi à minima les répertoires « os » et « updates »  (et tous leurs contenus)  de :<br>

http://mirror.centos.org/centos/6.7/

**Paramétrer sur chaque host les repo suivants pour un fonctionnement en local**<br>

/etc/yum.repos.d/CentOS-Base.repo

[base]<br>

name=CentOS-6.7 - Base<br>
baseurl=file:///var/tmp/Centos/6.7/os/x86_64/<br>
gpgcheck=1<br>
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-6<br>

#released updates<br>

[updates]

name=CentOS-6.7 - Updates<br>
baseurl=file:///var/tmp/Centos/6.7/updates/x86_64/<br>
gpgcheck=1<br>
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-6<br>

**remarque:** création d’un répertoire local qui contient les contenus « os » et « updates» de http://mirror.centos.org/centos/6.7/

/etc/yum.repos.d/ambari.repo 

[Updates-ambari-2.4.2.0]

name=ambari-2.4.2.0 - Updates
baseurl=file:///var/tmp/repo_local_ambari/ambari-2.4.2.0/centos6/<br>
gpgcheck=1<br>
gpgkey=file:///var/tmp/repo_local_ambari/ambari-2.4.2.0/centos6/RPM-GPG-KEY/RPM-GPG-KEY-Jenkins<br>
enabled=1<br>
priority=1<br>

**remarque :** création d’un répertoire local  qui contient le contenu  de l’archive  ambari-2.4.2.0-centos6.tar.gz<br>

/etc/yum.repos.d/ambari.repo<br>

[HDP-2.5.3.0]<br>

name=HDP-2.5.3.0<br>
baseurl=file:///var/tmp/repo_hdp/HDP/centos6/2.x/updates/2.5.3.0/<br>
path=/<br>
enabled=1<br>
gpgcheck=0<br>

**remarque :** création d’un répertoire local  qui contient le contenu  de l’archive  HDP-2.5.3.0-centos6-rpm.tar.gz <br>

/etc/yum.repos.d/HDP.repo<br>

[HDP-UTILS-1.1.0.21]<br>

name=HDP-UTILS-1.1.0.21<br>
baseurl=file:///var/tmp/repo_hdp/HDP-UTILS-1.1.0.21/repos/centos6/<br>
path=/<br>
enabled=1<br>
gpgcheck=0<br>

**remarque :** création d’un répertoire local  qui contient le contenu  de l’archive  HDP-UTILS-1.1.0.21-centos6.tar.gz <br>
<br>
**Actions :**<br>

**mettre en place le « ssh less » entre adminnode et les autres hosts du cluster**<br>

ssh-keygen sur adminnode<br>
copie de la valeur id_rsa.pub dans le fichier authorized_keys des  autres « hosts »<br>


**installer,  configurer et lancer ntp sur chaque hosts**<br>

yum install ntp<br>
chkconfig ntpd on<br>
service ntpd start<br>

**Fixer le /etc/hosts sur chaque host**<br>

192.168.1.39 adminnode.lenglet.fr<br>
192.168.1.40 masternode1.lenglet.fr<br>
192.168.1.41 masternode2.lenglet.fr<br>
192.168.1.42 datanode1.lenglet.fr<br>
192.168.1.43 datanode2.lenglet.fr<br>
192.168.1.44 datanode3.lenglet.fr<br>


**Fixer le hostname sur chaque host**<br>

Ex sur 192.168.1.39<br>

**Lancer la commande hostname adminnode.lenglet.fr**<br>
Vérifier avec la commande  hostname<br>

**Fixer le /etc/sysconfig/network  sur chaque host**<br>

Ex sur 192.168.1.39<br>


NETWORKING=yes<br>
HOSTNAME=adminnode.lenglet.fr<br>

**Désactiver le firewall sur chaque host**<br>

chkconfig iptables off<br>
etc/init.d/iptables save<br>
etc/init.d/iptables stop <br>
       
**Désactiver Selinux sur chaque host**<br>
     
Fixer SELINUX=disabled dans /etc/selinux/config<br>

**Yum update des différents package dans l’ordre suivant ( sur chaque host )**<br>

 1 - mettre uniquement  **CentOS-Base.repo** dans **/etc/yum.repos.d/**<br>
 lancer la commande  **yum update**<br>


 2 - rajouter **ambari.repo, HDP.repo, HDP-UTILS.repo**  dans **/etc/yum.repos.d/**<br>
 lancer la commande  **yum update**<br>

 
<br>
A cette étape,  si tout s’est bien passé ( principalement pendant l’installation des différents packages et de leurs dépendances) , on peut lancer l’installation d’ambari<br>

Lancer la commande **ambari-server setup**<br>

puis<br>

Lancer la commande **ambari-server start**<br>

Si tout est ok , accès à l’url web d’ambari :  http://192.168.1.39:8080 ( admin/admin )<br>

A la première connexion, un enchainement d’étape est proposé pour la mise en place du cluster et du déploiement des différents composants.<br>