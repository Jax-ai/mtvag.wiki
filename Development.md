# Deployment to WordPress server

**!! BACK-UP SERVER !!**

## 1. Create new Directory


```
sudo mkdir /opt/bitnami/apache2/htdocs/mtvag
```
```
cd /opt/bitnami/apache2/htdocs/mtvag
```

## 2. Initialize & Pull Git Repo

```
sudo git init
```
```
sudo git remote add origin https://github.com/MyCloudWebsite/mtvag.git
```
```
sudo git config --global --add safe.directory /opt/bitnami/apache2/htdocs/mtvag
```
```
sudo git pull origin master
```


## 3. Migrate Database

* Export data with MySQL Workbench


## 4. Setup wp-config.php

```
sudo nano wp-config.php
```


## 5. Setup Vhosts

```
cd /opt/bitnami/apache2/conf/vhosts
```
```
sudo nano mtvag-vhost.conf
```

```
<VirtualHost 127.0.0.1:80 _default_:80>
    ServerName mtvag.co.za
    ServerAlias mtvag.co.za
    DocumentRoot "/opt/bitnami/apache2/htdocs/mtvag"
    
    <Directory "/opt/bitnami/apache2/htdocs/mtvag">
        Options -Indexes +FollowSymLinks -MultiViews
        AllowOverride None
        Require all granted
        
        RewriteEngine On
        RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
        RewriteBase /
        RewriteRule ^index\.php$ - [L]
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteRule . /index.php [L]
    </Directory>
</VirtualHost>
```

```
sudo nano mtvag-ssl-vhost.conf
```

```
<VirtualHost 127.0.0.1:443 _default_:443>
    ServerName mtvag.co.za
    ServerAlias mtvag.co.za
    SSLEngine on
    SSLCertificateFile "/opt/bitnami/apache/conf/bitnami/certs/server.crt"
    SSLCertificateKeyFile "/opt/bitnami/apache/conf/bitnami/certs/server.key"
    DocumentRoot "/opt/bitnami/apache2/htdocs/mtvag"
    
    <Directory "/opt/bitnami/apache2/htdocs/mtvag">
        Options -Indexes +FollowSymLinks -MultiViews
        AllowOverride None
        Require all granted
        
        RewriteEngine On
        RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
        RewriteBase /
        RewriteRule ^index\.php$ - [L]
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteRule . /index.php [L]
    </Directory>
</VirtualHost>
```
```
sudo /opt/bitnami/ctlscript.sh restart apache
```



## 6. Setup Cloudflare subdomain


## 7. Remove wp-config.php from Git Pull
```
cd /opt/bitnami/apache2/htdocs/mtvag
```
```
sudo git update-index --assume-unchanged wp-config.php
```
