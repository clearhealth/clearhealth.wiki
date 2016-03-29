Tested with Karmic Koala

AMI = ami-bb709dd2

Connect as ubuntu user rather than root

sudo su root

apt-get -y update
apt-get -y upgrade
apt-get -y install php5 php5-cli php5-gd php5-memcache php5-xsl  php5-mcrypt php5-curl php5-mysql php-apc
apt-get -y install mysql-server

Note: edit /etc/my.cnf to set 100 max_connections (usually just need to un-comment line by removing #)
vi /etc/mysql/my.cnf

apt-get -y install memcached
apt-get -y install git git-core phpunit

a2enmod ssl
a2enmod rewrite
a2enmod expires
a2ensite default-ssl

Note: Edit apache config file to set AllowOverride to All for the /var/www directory entry
vi /etc/apache2/sites-enabled/default-ssl 
/etc/init.d/apache2 restart
mkdir /var/www/30
cd /var/www/30
git init
git pull git://github.com/clearhealth/ch3-dev-preview.git master

Note: Change error reporting values in /etc/php5/apache2/php.ini
Note: Set "memory_limit = 512M"  Why so high? Needed for processing large system update files though update manager, can be set to 16M for production operation
Note: Set "error_reporting = E_ALL"
Note: Set "display_errors = Off"
Note: Set "log_errors = On"
vi  /etc/php5/apache2/php.ini
/etc/init.d/apache2 restart

mysql -uroot
  create database clearhealth;
  create database clearhealth_test;
  quit
php makeAlterTables.php clearhealth-db-3.0.xml clearhealth
mysql -uroot clearhealth < sqlchanges.sql
mysql -uroot clearhealth < clearhealth-3.0-inserts.sql

mkdir /var/www/30/tmp
chown www-data -R /var/www/30/tmp
chown www-data /var/www/30/js/menuActions.js
memcached -M 256 -d -u nobody

cd /var/www/30/application/config
Edit app.ini
Set healthcloud.apiKey = "[register for apikey on www.healthcloud.org]";
Set healthcloud.updateServerUrl = "[shown with apikey after registering]/updates.raw"

cd /var/www/30
mkdir -p data/updates
chown -R www-data:www-data data

Login to your site at https://[yoursite]/30/

Username: admin
Password: admin

FireFox is the only officially supported browser for community edition at this time, chrome/safari support is being tested.
Goto admin->update manager and install all available updates