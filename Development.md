# [1. Initialize New Project](https://github.com/MyCloudWebsite/MyCloud/wiki/Development#1-initialize-new-project)

### 1.1 Pull Git Repository

- Using VSCode Clone Repo to folder


### 1.2 Navigate to Directory

```
cd /var/www/html/mtvag
```


# [2. Download WordPress](https://github.com/MyCloudWebsite/MyCloud/wiki/Development#2-download-wordpress)

### 2.1 Download and Install WordPress



```
sudo wget https://wordpress.org/latest.tar.gz
```
```
sudo tar -xzvf latest.tar.gz --strip-components=1
```
```
sudo rm latest.tar.gz
```

### 2.2 Setup wp-config.php

```
sudo mv wp-config-sample.php wp-config.php
```

### 2.3 Setup Permissions

```
sudo chown -R daemon:daemon /var/www/html/mtvag
```
```
sudo chmod -R 777 /var/www/html/mtvag
```

# [3. Run Setup Procedure](https://github.com/MyCloudWebsite/MyCloud/wiki/Development#3-run-setup-procedure)

### 3.1 Setup VHosts

Navigate to Vhosts
```
cd /etc/apache2/sites-available/
```

### 3.2 Create new Vhosts file

```
sudo nano mtvag.conf
```
```
<VirtualHost *:80>

        ServerName mtvag
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html/mtvag


        <Directory /var/www/html/mtvag>
                AllowOverride All
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>

```

### 3.3 Enable Site

```
sudo a2ensite mtvag.conf
```

### 3.4 Setup Database

```
sudo mysql -u root -p
```
```
CREATE DATABASE mtvag; 
CREATE USER 'mtvag'@'localhost' IDENTIFIED BY '!Mtvag202#'; 
GRANT ALL PRIVILEGES ON mtvag.* TO 'mtvag'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```
```
 sudo service apache2 restart
```

### 3.5 Configure wp-config.php with Database Details

```
/** Database Name*/
define( 'DB_NAME', 'mtvag' );

/** Database username */
define( 'DB_USER', 'mtvag' );

/** Database password */
define( 'DB_PASSWORD', '!mtvag202#' );

/** Database hostname */
define( 'DB_HOST', 'localhost' );

/** Database charset to use in creating database tables. */
define( 'DB_CHARSET', 'utf8' );

/** The database collate type. Don't change this if in doubt. */
define( 'DB_COLLATE', '' );

define('WP_HOME','http://192.168.50.147/mtvag'); 
define('WP_SITEURL','http://192.168.50.147/mtvag');

define('FS_METHOD', 'direct');
```

### 3.5 Run Through WordPress Wizard & Save Passwords in Keep

```
localhost/mtvag
```


### 3.6 Setup CLI Script

```
cd /home/dev/Documents/scripts
```
```
sudo mkdir mtvag
```
```
cd /home/dev/Documents/scripts/mtvag
```

### 3.7 Create Script File:

```
sudo nano site_setup.sh
```

### 3.8 Add Script

```
#!/bin/bash

export SITE_NAME="mtvag";  
export SITE_TITLE="mtvag"; 
export TAGLINE="Supply Chain Management";  
export ADMIN_EMAIL="jacques@mycloudwebsite.co.za";
export TIMEZONE="Africa/Johannesburg";

wp_path="/var/www/html/mtvag"

# Delete Plugins
wp --path=$wp_path plugin delete --all --allow-root

#install default Plugins
plugins=('elementor' 'cloudflare' 'google-site-kit' 'updraftplus' 'wordpress-seo' 'official-facebook-pixel' 'hide-admin-notices' 'wp-mail-smtp' 'classic-editor')
for plugin in "${plugins[@]}"
do
   wp --path=$wp_path plugin install $plugin --activate --allow-root
done

# Install the Astra theme
wp --path=$wp_path theme install astra --activate --allow-root

# WordPress Setttings
wp --path=$wp_path option update blogname "$SITE_NAME" --allow-root
wp --path=$wp_path option update blogname "$SITE_TITLE" --allow-root
wp --path=$wp_path option update blogdescription "$TAGLINE" --allow-root
wp --path=$wp_path option update admin_email "$ADMIN_EMAIL" --allow-root
wp --path=$wp_path option update timezone_string "$TIMEZONE" --allow-root

#disable comments
wp --path=$wp_path option update default_comment_status 'closed' --allow-root
wp --path=$wp_path option update default_ping_status 'closed' --allow-root
wp --path=$wp_path option update default_pingback_flag '0' --allow-root
wp --path=$wp_path option update default_trackbacks_flag '0' --allow-root

# Set Language
wp --path=$wp_path language core install en_ZA --allow-root
wp --path=$wp_path site switch-language en_ZA --allow-root
```

### 3.9 Make Script Executable

```
sudo chmod +x site_setup.sh
```

### 3.10 Run Script

```
sudo ./site_setup.sh
```
