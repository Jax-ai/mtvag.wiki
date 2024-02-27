When you need to download an existing website

# 1. Clone Git Repository in VSCode

```
File > New Window
```
```
Clone Git Repo
```
```
Save in the html folder (/var/www/html/)
```
```
Mane a new branch in VSCpde
```


# 2. Setup Database

```
sudo mysql -u root -p
```
```
CREATE DATABASE mtvag; 
CREATE USER 'mtvag'@'localhost' IDENTIFIED BY '!mtvag202#'; 
GRANT ALL PRIVILEGES ON *.* TO 'mtvag'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```
```
 sudo service apache2 restart
```


# 3. Import Database


- Copy latest database file from Code to Documents
--> /var/www/html/

- Open MySQL Workbench

- Create a new Connection -> Website credentials

- Open Connection -> Server > Import

- Select => Self Contained

- Select Database file from Documents

- Select Schema

- Start Import

# 4. Run this code in MySQL Workbench
```
use mtvag;

UPDATE wp_options SET option_value = 'http://127.0.0.1/mtvag'
WHERE option_id = 1;

UPDATE wp_options SET option_value = 'http://127.0.0.1/mtvag'
WHERE option_id = 2;

RESET MASTER;
```


# 5. Change wp-config.php 
```
 --> COPY LOCAL CONFIG
```
