A sample script to install OSEM in passenger: CEntOS-7+Apache

```bash
#!/bin/bash -x

# install apache and apache devel libs
yum install -y libcurl-devel httpd httpd-devel apr-devel apr-util-devel

# install SGBD
yum install -y mariadb-server

# enable mariadb and apache server serices
systemctl enable mariadb
systemctl enable httpd

# install passenger
gem install passenger --version 5.1.12

# install passenger apache module
passenger-install-apache2-module --auto
if [ ! $? -eq 0 ]; then echo [ ERROR ]; exit 1; fi

# setup passenger in apache2
passenger-install-apache2-module --snippet > /etc/httpd/conf.modules.d/passenger_alias.load.conf

# checking passenger setup
passenger-config validate-install --auto --validate-apache2
if [ $? -eq 0 ]; then echo [ OK ]; else exit 1; fi

# setup apache vhost for OSEM
cat << EOF > /etc/httpd/conf.d/00-osem.conf
<VirtualHost *:80>
  ServerName default
  ServerAdmin root@localhost
  DocumentRoot /var/www/html/osem/public

  # RailsEnv production (this is the default)
  #SetEnv RAILS_ENV production

  <Directory /var/www/html/osem/public>
    Allow from all
    Options -MultiViews
  </Directory>
</VirtualHost>
EOF

iptables -I INPUT -p tcp --dport 80 -j ACCEPT

# .env.production setup
# production DB setup
# asset rake setup
#export SECRET_KEY_BASE
export RAILS_ENV=production

git clone /vagrant /var/www/html/osem
pushd /var/www/html/osem

cp dotenv.example .env.production
echo '# .env.production setup
SECRET_KEY_BASE=ef2eb183bd5b1539ee6ee63d9b2376d0b66785d092176a3c83bde1ef49d4092b404348f8a391661542e326bc4151da8b7b293b24deb4090c09152fdaad8ef5bb
RAILS_ENV=production
OSEM_NAME="DevOps-DF LEG"' >> .env.production

cat << EOF < /var/www/html/osem/config/database.yml
production:
 adapter: mysql2
 encoding: utf8
 database: osem
 username: username
 password: password
EOF

bundle install
bundle exec rake assets:precompile


# tentar Mailgun: https://launchschool.com/blog/handling-emails-in-rails
echo '
OSEM_SMTP_ADDRESS="smtp.gmail.com"
OSEM_SMTP_PORT="587"
OSEM_SMTP_USERNAME="devops.df@gmail.com"
OSEM_SMTP_PASSWORD="NzLHGsc>5<CKA|6c"
OSEM_SMTP_AUTHENTICATION="true"
OSEM_SMTP_DOMAIN="gmail.com"
OSEM_SMTP_ENABLE_STARTTLS_AUTO="true"
OSEM_SMTP_OPENSSL_VERIFY_MODE="none"' >> .env.production

# DB setup
# systemctl enable mariadb
# systemctl enable httpd
# mysql_secure_installation
# CREATE USER 'db_osem_username'@'localhost' IDENTIFIED BY 'db_osem_userpass';
# GRANT ALL ON osem.* TO 'db_osem_username'@'localhost';
systemctl start mariadb
mysql -e "GRANT ALL PRIVILEGES ON osem.* to 'username'@'%' IDENTIFIED BY 'password';"
bundle exec rake db:setup

# Filesystem Ownership
# File permissions, recursive
# Dir permissions, recursive
# SELinux serve files off Apache, resursive
# Allow write only to specific dirs
chown apache:apache -R /var/www/html/osem
cd /var/www/html/osem/
find . -type f -exec chmod 0644 {} \;
find . -type d -exec chmod 0755 {} \;
chcon -t httpd_sys_content_t /var/www/html/osem -R
chcon -t httpd_sys_rw_content_t /var/www/html/osem/tmp -R
chcon -t httpd_sys_rw_content_t /var/www/html/osem/public -R
```