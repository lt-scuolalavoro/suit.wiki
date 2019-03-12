# How to set the log-in system for Apache
## Install the Apache Utilities Package
Install the Apache Utilities Package by using the following commands:
```
sudo apt-get update
sudo apt-get install apache2 apache2-utils
```
## Create the Password File
You have to specify a username (<b>admin</b> is recommended) at the end of the command to create a new entry within the file:
```
sudo htpasswd -c /etc/apache2/.htpasswd admin
```
You will be asked to supply and confirm a password for the user. Insert <b>admin</b> as a password.
## Configure Apache Password Authentication
Type the following command in the terminal in order to change the Apache configuration.
```
echo "<VirtualHost *:80>
ServerAdmin webmaster@localhost
DocumentRoot /var/www/html
ErrorLog ${APACHE_LOG_DIR}/error.log
CustomLog ${APACHE_LOG_DIR}/access.log combined
<Directory \"/home/$USER/suit/www/new\">
AuthType Basic
AuthName \"Required admin password\"
AuthUserFile /etc/apache2/.htpasswd
Require valid-user
</Directory>
</VirtualHost>" | sudo tee /etc/apache2/sites-enabled/000-default.conf
```
## Configuring Access Control with .htaccess Files
Type the following command in the terminal:
```
sudo nano /etc/apache2/apache2.conf
```
Now, in the "\<Directory\>" section, you have to replace all the "AllowOverride <b>None</b>" with "AllowOverride <b>All</b>". Then, always in the "\<Directory\>" section, add this piece of text (be careful to insert <b>your</b> Linux username):
```
<Directory /home/YOURUSERNAME/suit/www/new/>
    AllowOverride All
    Require all granted
</Directory>
```
Remember to save the changes by typing <b>CTRL+X</b> to exit from nano, <b>y</b> to save and then <b>enter</b>.<br>
Now, type the following command:
```
echo "AuthType Basic
AuthName \"Restricted Content\"
AuthUserFile /etc/apache2/.htpasswd
Require valid-user" | sudo tee ~/suit/www/new/.htaccess
```
This will create a file into the Suit directory that allows the Apache server to show up the log-in system.<br>
Now, restart the Apache server by typing this command in the terminal:
```
systemctl restart apache2
```
## Test the log-in system
In your browser, go to <b>localhost/suit/new/home.html</b> and you'll see a screen like this:<br><br>
![](https://assets.digitalocean.com/articles/apache_password_1404/password_prompt.png)
## Set the HTTPS protocol for the site
Now, follow [this guide](https://github.com/lt-scuolalavoro/suit/wiki/How-to-set-the-HTTPS-protocol-for-the-site) in order to set the HTTPS protocol for the site