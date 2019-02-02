In order to avoid several possible issues during the setup, it is highly recommended to work on Linux.\
If you are not on Linux, you can create a virtual machine, otherwise you can directly jump [here](https://github.com/lt-scuolalavoro/suit/wiki/Environment-setup/#2-install-gcc-libmysqlclient-and-git).
### 1. Set the virtual machine up 
Chose between these two virtualization softwares:
* [Virtual Box](https://github.com/lt-scuolalavoro/suit/wiki/Virtual-Box---Ubuntu-Installation-guide) - Recommended for high perfomance computers (Intel i7 processors).
* [VMware](https://github.com/lt-scuolalavoro/suit/wiki/VMWare---Ubuntu-installation-guide/) - Recommended for medium-low performance computers (Intel i5 processors or lower).

##### Now you should open this readme file in your virtual machine, so you can easily click on the links or copy and paste the commands.

### 2. Install gcc, libmysqlclient and git
In the Ubuntu terminal:
```
sudo apt install gcc libmysqlclient-dev git
```
### 3. Install LAMP
__Install LAMP by using the following command in the terminal:__
```
sudo apt install apache2 ; sudo apt install mysql-server ; sudo apt install php-pear php-fpm php-dev php-zip php-curl php-xmlrpc php-gd php-mysql php-mbstring php-xml libapache2-mod-php 
```
__Enable the services:__
```
sudo systemctl enable mysql apache2
```
### 4. Configure the site
__Clone the repository:__ Click [here](https://github.com/lt-scuolalavoro/suit#clone-the-repository)
Note: if you don't clone the repository in your home directory, you will have problems.

__Configure the site by using the following command in the terminal:__
```
echo "Alias /suit \"/home/$USER/suit/www\"
  
   <Directory \"/home/$USER/suit/www\">
      Options Indexes FollowSymLinks ExecCGI
      AllowOverride None
      Require all granted
      AddHandler cgi-script .cgi
   </Directory>" | sudo tee /etc/apache2/conf-available/suit.conf && sudo a2enconf suit && sudo a2enmod cgi && sudo systemctl reload apache2 && sudo systemctl restart apache2
```
It creates the configuration file with the Alias and Directory settings, enables the site and reloads Apache.
### 5. Set the database up
Move to suit directory and run this command in the terminal:
```
sudo bin/setupDb.exe
```
Remove mysql password with these commands:\
Enter mysql client with:
```
sudo mysql
```
After entering the client, execute the following query:
```
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '';
```
### 6. Install your favorite editor/IDE
Suggested editors:
* [Visual Studio Code](https://snapcraft.io/vscode) - Nice git integration
* [Sublime Text](https://snapcraft.io/sublime-text)

IDEs:
* [Eclipse](https://snapcraft.io/eclipse)